平时我们在初始化各种第三方SDK时一般都会放在Application的onCreate方法中，如果不做异步处理的话，直接使用默认同步的方式，那么随着SDK的增多或者SDK的初始化时间很长，我们的App启动速度会变长，影响用户体验，所以我们需要处理做一下启动优化：

在这里我使用了个人觉得蛮好用的第三方库 [Anchors-支持同异步依赖任务初始化 Android 启动框架](https://github.com/YummyLau/Anchors/blob/master/README-zh.md)，  当然你觉得不好用的话可以用官方的Jetpack组件之一 [App Startup](https://developer.android.google.cn/topic/libraries/app-startup)

具体在项目中Application中使用：
```
open class BaseApplication : Application(){

   override fun onCreate() {
        super.onCreate()
        ........
        val processName = currentProcessName
        if (processName == packageName) {
            // 主进程初始化
            onMainProcessInit()
        } else {
            // 其他进程初始化
            processName?.let { onOtherProcessInit(it) }
        }
   }
   
   open fun onMainProcessInit() {
        /**
         * 代码的初始化请不要放在onCreate直接操作，按照下面新建异步方法
         */
        AnchorsManager.getInstance()
            .debuggable(BuildConfig.DEBUG)
            //设置锚点
            .addAnchor(InitNetWork.TASK_ID,InitUtils.TASK_ID,InitComm.TASK_ID,InitAppLifecycle.TASK_ID,InitToast.TASK_ID).start(
                Project.Builder("app", AppTaskFactory())
                    .add(InitNetWork.TASK_ID)
                    .add(InitComm.TASK_ID)
                    .add(InitUtils.TASK_ID)
                    .add(InitToast.TASK_ID)
                    .add(InitAppLifecycle.TASK_ID)
                    .build())
    }
   
}

```
**后面我们所有的项目初始化都在 AppTaskFactory中写，下面我写了2个初始化示例：**
```
object TaskCreator : TaskCreator {
    override fun createTask(taskName: String): Task {
        return when (taskName) {
            InitNetWork.TASK_ID -> InitNetWork()
            InitComm.TASK_ID -> InitComm()
            InitUtils.TASK_ID -> InitUtils()
            InitToast.TASK_ID -> InitToast()
            InitAppLifecycle.TASK_ID -> InitAppLifecycle()
            else -> InitDefault()
        }
    }
}

/**
 * 示例：初始化网络 
 * 第一个参数为你的初始化任务Id 
 * 第二个参数表示这个初始化任务是否是异步初始化，注意:如果这个任务里面的SDK支持异步初始化的可以写true 
 */
class InitNetWork : Task(TASK_ID, true) {
    companion object {
        const val TASK_ID = "1"
    }
    override fun run(name: String) {
        //传入自己的OKHttpClient 并添加了自己的拦截器
        RxHttp.init(NetHttpClient.getDefaultOkHttpClient().run {
            addInterceptor(MyHeadInterceptor())//自定义头部拦截器
            addInterceptor(LogInterceptor())//添加Log拦截器
        }.build()
    }
}

/**
 * 示例：初始化一些工具类 
 * 第一个参数为你的初始化任务Id 
 * 第二个参数表示这个初始化任务是否是异步初始化，注意:如果这个任务里面的SDK不支持异步初始化的可以写false
 */
class InitToast: Task(TASK_ID, false) {
    companion object {
        const val TASK_ID = "2"
    }
    override fun run(name: String) {
        //初始化吐司 这个吐司必须要主线程中初始化
        ToastUtils.init(appContext)
        ToastUtils.setGravity(Gravity.BOTTOM, 0, 100.dp)
    }
}

```



