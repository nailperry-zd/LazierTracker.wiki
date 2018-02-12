## 应用于Android无埋点的Gradle插件解析

个人是比较严重的拖延症患者，插件其实早在一年前就开发好了，然后一直想写一篇总结性的技术文章梳理一下整个摸索过程，结果一直拖拖拖~到现在😏。

自定义插件涉及到几个知识点，比如Gradle构建工具、Groovy语法、Gradle插件开发流程等等。这些知识我就默认大家都知道了。想学习或温习的可以参考：

- [深入理解 Android 之 Gradle](http://wiki.jikexueyuan.com/project/deep-android-gradle/)
- [Gradle Android Plugin 中文手册](https://chaosleong.gitbooks.io/gradle-for-android/content/)
- [在AndroidStudio中自定义Gradle插件](在AndroidStudio中自定义Gradle插件)。

### 这个插件用来做什么？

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

### 插件是如何与应用关联起来的？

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
        initDir(project);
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
    }

    def static registerTransform(Project project) {
//        def isApp = project.plugins.hasPlugin("com.android.application")
        BaseExtension android = project.extensions.getByType(BaseExtension)
        InjectTransform transform = new InjectTransform(project)
        android.registerTransform(transform)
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

未完待续...

