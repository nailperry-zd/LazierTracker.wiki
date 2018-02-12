# 应用于Android无埋点的Gradle插件解析

个人是比较严重的拖延症患者，插件其实早在一年前就开发好了，然后一直想写一篇总结性的技术文章梳理一下整个摸索过程，结果一直拖拖拖~到现在😏。

自定义插件涉及到几个知识点，比如Gradle构建工具、Groovy语法、Gradle插件开发流程等等。这些知识我就默认大家都知道了。想学习或温习的可以参考：

- [深入理解 Android 之 Gradle](http://wiki.jikexueyuan.com/project/deep-android-gradle/)
- [Gradle Android Plugin 中文手册](https://chaosleong.gitbooks.io/gradle-for-android/content/)
- [在AndroidStudio中自定义Gradle插件](在AndroidStudio中自定义Gradle插件)。

## 这个插件用来做什么？

试想一下我们代码埋点的过程：首先定位到事件响应函数，例如Button的onClick函数，然后在该事件响应函数中调用SDK数据搜集接口。

```java
Button btnLogin = (Button) findViewById(R.id.btn_login);

btnLogin.setOnClickListener(new View.OnClickListener() {
    @Override
    public void onClick(View v) {
    	...
    	DATracker.getInstance().trackEvent(Constant.EVENT_LOGIN_METHOD);
    }
});
```

下面，我们介绍使用gradle插件自动在目标响应函数中插入SDK数据搜集代码，达到自动埋点的目的。本文对此的实战即通过字节码插桩，在class文件编译成dex之前（同时也是proguard操作之前），遍历所有要编译的class文件并对其中符合条件的方法进行修改，注入我们要调用的SDK数据搜集代码，从而实现自动埋点的目的。

## 插件是如何与应用关联起来的？

为了方便开发，新建一个Android项目，然后开发只针对当前项目的Gradle插件。针对当前项目开发Gradle插件相对较简单，但必须注意的是：

> 新建的Module名称必须为BuildSrc

目录结构示意如下：

 ![插件工程目录](http://nos.netease.com/knowledge/19648cce-e111-4d26-b17a-1b17d66ef18c) 
 
然后自定义Gradle插件类：
 
 ```java
 package com.codelessda.plugin

import com.android.build.gradle.BaseExtension
import com.codelessda.plugin.utils.DataHelper
import com.codelessda.plugin.utils.Log
import org.gradle.api.Plugin
import org.gradle.api.Project

class InjectPluginImpl implements Plugin<Project> {
    @Override
    void apply(Project project) {
        project.extensions.create('codelessdaConfig', InjectPluginParams)
        registerTransform(project)
        ...
    }
    
    ...
}
 ```
 
然后在app module的`build.gradle`中引入自定义插件：

```java
apply plugin: com.codelessda.plugin.InjectPluginImpl

codelessdaConfig {
    //this will determine the name of this plugin transform, no practical use.
    pluginName = 'myPluginTest'
    //turn this on to make it print help content, default value is true
    showHelp = true
    //this flag will decide whether the log of the modifying process be printed or not, default value is false
    keepQuiet = false
    //this is a kit feature of the plugin, set it true to see the time consume of this build
    watchTimeConsume = false

    //this is the most important part, 3rd party JAR packages that want our plugin to inject;
    //our plugin will inject package defined in 'AndroidManifest.xml' and 'butterknife.internal.butterknife.internal.DebouncingOnClickListener' by default.
    //structure is like ['butterknife.internal','com.a.c'], type is HashSet<String>.
    //You can also specify the name of the class;
    //example: ['com.xxx.xxx.BaseFragment']
    targetPackages = ['okhttp3']
}
```

可能有人对`apply plugin: com.codelessda.plugin.InjectPluginImpl`不是很理解，没关系，那下面这个呢：

```java
apply plugin: 'com.android.library' <==如果是编译 Library，则加载此插件
apply plugin: 'com.android.application' <==如果是编译 Android APP，则加载此插件
```

Project 的 API 请戳 [Project](https://docs.gradle.org/current/javadoc/org/gradle/api/Project.html)。apply 其实是 Project 实现的 PluginAware 接口定义的:

 ![apply函数](http://nos.netease.com/knowledge/57d02549-4d36-4e3a-a1c7-d543d91630b6?imageView) 
 
 apply函数接收多种参数，上述用法调用的其实是`void apply(Map<String,?> options)`：
 
  ![apply plugin](http://nos.netease.com/knowledge/930337bb-34b6-4e32-bd13-5c1dd96094c7?imageView) 

plugin 作为Map Key，表示加载指定id的插件。

回到`apply plugin: com.codelessda.plugin.InjectPluginImpl`，它表示加载id为`com.codelessda.plugin.InjectPluginImpl`的插件，也就是我们的自定义插件。

`apply plugin: com.codelessda.plugin.InjectPluginImpl`这一行会导致直接执行`com.codelessda.plugin.InjectPluginImpl`插件的`void apply(Project project)`方法，传入app module的`build.gradle`对应的 Project 对象。

>知识拓展：
>
>每一个`build.gradle`文件都会转换成一个 Project 对象。通过 Project 对象可以访问到`build.gradle`中的各种配置。

拿到了app module的`build.gradle`对应的 Project 对象，自然就能通过 `project.codelessdaConfig`访问传入的一些配置项喽。例如：

```java
project.afterEvaluate {
    Log.setQuiet(project.codelessdaConfig.keepQuiet);
    Log.setShowHelp(project.codelessdaConfig.showHelp);
    Log.logHelp();
    if (project.codelessdaConfig.watchTimeConsume) {
        Log.info "watchTimeConsume enabled"
        project.gradle.addListener(new TimeListener())
    } else {
        Log.info "watchTimeConsume disabled"
    }
}
```

讲到这里，相信大家已经清楚，我们的自定义插件是如何应用到app module的了吧。

## Transform代码注入原理

从`1.5.0-beta1`开始，android的gradle插件引入了`com.android.build.api.transform.Transform`（[transform-api](http://tools.android.com/tech-docs/new-build-system/transform-api)），可以用于在android 打包、class转换成dex过程中，加入开发者自定义的处理逻辑。

### 初识Transform

Transform的工作流程

![Transform的工作流程](http://nos.netease.com/knowledge/9864d9c9-1c0a-472f-873e-c8cb06e047bd?imageView&thumbnail=980x0)

Transform每次都是将一个输入进行处理，然后将处理结果输出，而输出的结果将会作为另一个Transform的输入。

理解Transform需要先了解一些概念：

概念 | 描述
---|---
TransformInput | 输入文件：DirectoryInput集合与JarInput集合
DirectoryInput | 以源码方式参与项目编译的所有目录结构及其目录下的源码文件
JarInput | 以jar包方式参与项目编译的所有本地jar包或远程jar包
TransformOutputProvider | Transform的输出
Scope | 作用域：PROJECT、SUB_PROJECTS、EXTERNAL_LIBRARIES等
ContentType | 文件的类型：CLASSES、RESOURCES、DEX、NATIVE_LIBS等

> 知识拓展：
> 
> 通过 Scope 和 ContentType 可以组成一个资源流。例如，PROJECT 和 CLASSES，表示了主项目中java 编译成的 class 组成的一个资源流。再如，SUB_PROJECTS 和 CLASSES ，表示的是本地子项目中的 java 编译成的 class 组成的一个资源流。Transform 用来处理和转换这些流。

Transform是一个抽象类，我们需要自定义一个Transform，并实现必要的几个方法：

```java
public class InjectTransform extends Transform {
    @Override
    public String getName() {
        return "xxxxxx";
    }

    @Override
    public Set<QualifiedContent.ContentType> getInputTypes() {
    	// 配置 Transform 的输入类型为 Class
        return TransformManager.CONTENT_CLASS;
    }

    @Override
    public Set<QualifiedContent.Scope> getScopes() {
    	// 配置 Transform 的作用域为全工程
        return TransformManager.SCOPE_FULL_PROJECT;
    }

    @Override
    public boolean isIncremental() {
        return false;
    }

    @Override
    public void transform(
            @NonNull Context context,
            @NonNull Collection<TransformInput> inputs,
            @NonNull Collection<TransformInput> referencedInputs,
            @Nullable TransformOutputProvider outputProvider,
            boolean isIncremental) throws IOException, TransformException, InterruptedException {
        // ...
    }
}
```

下面一一解释这几个方法：

- getName 

	指明本Transform的名字，随意

- getInputTypes 

	指明Transform的输入类型，例如，返回 TransformManager.CONTENT_CLASS 表示配置 Transform 的输入类型为 Class。

- getScopes 

	指明Transform的作用域，例如，返回 TransformManager.SCOPE_FULL_PROJECT 表示配置 Transform 的作用域为全工程。
	
- isIncremental 
 		
	指明是否是增量构建
 		
- transform 

	用于处理具体的输入输出，核心操作都在这里。上例中，配置 Transform 的输入类型为 Class， 作用域为全工程，因此在`transform`方法中，inputs 会传入工程内所有的 class 文件。

定义好 Transform 后，接下来要在自定义的Plugin中注册该Transform，从而添加到android编译流程中。

```java
class InjectPluginImpl implements Plugin<Project> {
    @Override
    void apply(Project project) {
        ...
        registerTransform(project)
    }

    def static registerTransform(Project project) {
        BaseExtension android = project.extensions.getByType(BaseExtension)
        InjectTransform transform = new InjectTransform(project)
        android.registerTransform(transform)
    }
}
```

#### Transform的工作原理

Gradle 包中有一个 TransformManager 的类，用来管理所有的 Transform，其中，TransformManager 包含`addTransform`方法：

```java
public <T extends Transform> AndroidTask<TransformTask> addTransform(
        @NonNull TaskFactory taskFactory,
        @NonNull TransformVariantScope scope,
        @NonNull T transform,
        @Nullable TransformTask.ConfigActionCallback<T> callback) {
           ...
           transforms.add(transform);
           
           // create the task...
	        AndroidTask<TransformTask> task = taskRegistry.create(
	                taskFactory,
	                new TransformTask.ConfigAction<>(
	                        scope.getFullVariantName(),
	                        taskName,
	                        transform,
	                        inputStreams,
	                        referencedStreams,
	                        outputStream,
	                        callback));
           ...
           return task;
       }
   }
}
```

显然，`addTransform`方法在执行的过程中，会将 T (T extends Transform) 包装成一个 TransformTask 对象，并进一步包装成AndroidTask对象。所以可以理解为一个 Transform 就是一个 Task。该 Task 执行时，gradle引擎会去调用含有@TaskAction注解的方法，TransformTask类拥有Transfrom类型字段，其`transform`方法被标记为@TaskAction，且TransformTask的`transform`方法最终调用了Transfrom的`transform`方法。

```java
/**
 * A task running a transform.
 */
@ParallelizableTask
public class TransformTask extends StreamBasedTask implements Context {

    private Transform transform;
    Collection<SecondaryFile> secondaryFiles = null;

    public Transform getTransform() {
        return transform;
    }

    ...
    
    @TaskAction
    void transform(final IncrementalTaskInputs incrementalTaskInputs)
            throws IOException, TransformException, InterruptedException {
            ...
			ThreadRecorder.get().record(ExecutionType.TASK_TRANSFORM, executionInfo,
			        getProject().getPath(), getVariantName(), new Recorder.Block<Void>() {
			            @Override
			            public Void call() throws Exception {
			
			                transform.transform(new TransformInvocationBuilder(TransformTask.this)
			                        .addInputs(consumedInputs.getValue())
			                        .addReferencedInputs(referencedInputs.getValue())
			                        .addSecondaryInputs(changedSecondaryInputs.getValue())
			                        .addOutputProvider(outputStream != null
			                                ? outputStream.asOutput()
			                                : null)
			                        .setIncrementalMode(isIncremental.getValue())
			                        .build());
			                return null;
			            }
			        });
    }
}
```

Gradle 的包中有一个 TaskManager 类，管理所有的 Task 执行。 其中有一个`createPostCompilationTasks`方法：

```java
    public void createPostCompilationTasks(
            @NonNull TaskFactory tasks,
            @NonNull final VariantScope variantScope) {
        ...
        // ----- External Transforms -----
        // 添加自定义的 Transform
        List<Transform> customTransforms = extension.getTransforms();
        List<List<Object>> customTransformsDependencies = extension.getTransformsDependencies();

        for (int i = 0, count = customTransforms.size() ; i < count ; i++) {
            Transform transform = customTransforms.get(i);
            AndroidTask<TransformTask> task = transformManager
                    .addTransform(tasks, variantScope, transform);
            ...
        }
        ...
        // ----- Minify next -----
        // minifyEnabled 为 true 表示开启混淆
        // 添加 Proguard Transform
        if (isMinifyEnabled) {
            boolean outputToJarFile = isMultiDexEnabled && isLegacyMultiDexMode;
            createMinifyTransform(tasks, variantScope, outputToJarFile);
        }
        ...
        
        // non Library test are running as native multi-dex
        if (isMultiDexEnabled && isLegacyMultiDexMode) {
            ...
            // 添加 JarMergeTransform
            // create a transform to jar the inputs into a single jar.
            if (!isMinifyEnabled) {
                // merge the classes only, no need to package the resources since they are
                // not used during the computation.
                JarMergingTransform jarMergingTransform = new JarMergingTransform(
                        TransformManager.SCOPE_FULL_PROJECT);
                variantScope.addColdSwapBuildTask(
                        transformManager.addTransform(tasks, variantScope, jarMergingTransform));
            }

            // 添加 MultiDex Transform
            // create the transform that's going to take the code and the proguard keep list
            // from above and compute the main class list.
            MultiDexTransform multiDexTransform = new MultiDexTransform(
                    variantScope,
                    extension.getDexOptions(),
                    null);
            multiDexClassListTask = transformManager.addTransform(
                    tasks, variantScope, multiDexTransform);
            multiDexClassListTask.optionalDependsOn(tasks, manifestKeepListTask);
            variantScope.addColdSwapBuildTask(multiDexClassListTask);
        }
        ...
        // 添加 Dex Transform
        // create dex transform
        DefaultDexOptions dexOptions = DefaultDexOptions.copyOf(extension.getDexOptions());
        ...
    }
```

该方法在 javaCompile 之后调用， 会遍历所有的 Transform，然后一一添加进 TransformManager。 添加完自定义的 Transform 之后，再添加 Proguard, JarMergeTransform, MultiDex, Dex 等 Transform。所以，现在应该清楚为什么Transform可以在编译之后、class转换成dex之前，加入开发者自定义的处理逻辑了吧。

原理篇就讲这么多了，欲知更多，可以参考：

- [Android Plugin Transform 初探](https://www.jianshu.com/p/c9ce643e2f22)
- [如何理解 Transform API](https://www.jianshu.com/p/37df81365edf)

### 注入代码的时机

我们可以先看一个`transform`的例子，它将不做任何处理，只是将输入原样输出：

```java
@Override
public Set<QualifiedContent.ContentType> getInputTypes() {
	// 配置 Transform 的输入类型为 Class
    return TransformManager.CONTENT_CLASS;
}

@Override
public Set<QualifiedContent.Scope> getScopes() {
	// 配置 Transform 的作用域为全工程
    return TransformManager.SCOPE_FULL_PROJECT;
}
    
@Override
void transform(Context context, Collection<TransformInput> inputs,
               Collection<TransformInput> referencedInputs,
               TransformOutputProvider outputProvider, boolean isIncremental)
        throws IOException, TransformException, InterruptedException {
    // Transform的inputs有两种类型，一种是目录，一种是jar包，要分开遍历
    inputs.each { TransformInput input ->
        //对类型为“文件夹”的input进行遍历
        input.directoryInputs.each { DirectoryInput directoryInput ->
            //文件夹里面包含的是我们手写的类以及R.class、BuildConfig.class以及R$XXX.class等

            // 获取output目录
            def dest = outputProvider.getContentLocation(directoryInput.name,
                    directoryInput.contentTypes, directoryInput.scopes,
                    Format.DIRECTORY)

            // 将input的目录复制到output指定目录
            FileUtils.copyDirectory(directoryInput.file, dest)
        }
        //对类型为jar文件的input进行遍历
        input.jarInputs.each { JarInput jarInput ->

            //jar文件一般是第三方依赖库jar文件

            // 重命名输出文件（同目录copyFile会冲突）
            def jarName = jarInput.name
            def md5Name = DigestUtils.md5Hex(jarInput.file.getAbsolutePath())
            if (jarName.endsWith(".jar")) {
                jarName = jarName.substring(0, jarName.length() - 4)
            }
            //生成输出路径
            def dest = outputProvider.getContentLocation(jarName + md5Name,
                    jarInput.contentTypes, jarInput.scopes, Format.JAR)
            //将输入内容复制到输出
            FileUtils.copyFile(jarInput.file, dest)
        }
    }
}
```

在这个例子中，由于配置了 Transform 的输入类型为 Class， 作用域为全工程，因此在`transform`方法中，inputs 会传入工程内所有的 class 文件。inputs 为Collection<TransformInput> 集合对象，集合元素 TransformInput 定义如下：

```java
public interface TransformInput {

    /**
     * Returns a collection of {@link JarInput}.
     */
    @NonNull
    Collection<JarInput> getJarInputs();

    /**
     * Returns a collection of {@link DirectoryInput}.
     */
    @NonNull
    Collection<DirectoryInput> getDirectoryInputs();
}
```

看接口方法可知，inputs 包含了 jar 包和目录。也就是说，`transform`方法可以遍历到源码目录中java类对应的class文件，也可以遍历到第三方jar包内的class文件，此时不注入代码更待何时呢？如下图所示，我们可以分别遍历源码目录&jar包，对满足修改条件的class文件或jar包进行修改，将修改后的文件输出：

![遍历目录](http://nos.netease.com/knowledge/d9ac8092-c272-43dc-a5b3-f6aaabee2e70?imageView&thumbnail=980x0)

![遍历jar](http://nos.netease.com/knowledge/de520170-0dee-43ff-82e1-5355e279165d?imageView&thumbnail=980x0)

## 如何修改字节码?