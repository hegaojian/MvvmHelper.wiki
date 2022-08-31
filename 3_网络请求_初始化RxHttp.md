本框架的网络请求是基于RxHttp封装的，使用时 建议在Application中初始化，不然会使用默认的网络请求配置

```gradle
open class App: Application(){
   
   override fun onCreate() {
        super.onCreate()
        //框架初始化
        MvvmHelper.init(this,BuildConfig.DEBUG)
        //网络请求初始化
        NetHttpClient.init() 
        ........
   }
}

```

```gradle
object NetHttpClient {

    /**
     * 网络请求初始化设置
     */
    fun init(){
        RxHttpPlugins.init(getDefaultOkHttpClient().build())
    }

    /**
     * 请求配置自定义 有很多配置，可以看 RxHttp[https://github.com/liujingxing/rxhttp] 文档 ，这里我只是简单的写几个
     * @return OkHttpClient.Builder
     */
    private fun getDefaultOkHttpClient():  OkHttpClient.Builder {
        val sslParams = HttpsUtils.getSslSocketFactory()
        return OkHttpClient.Builder()
            .connectTimeout(15, TimeUnit.SECONDS)//读取连接超时时间 15秒
            .readTimeout(15, TimeUnit.SECONDS)//读取连接超时时间 15秒
            .writeTimeout(15, TimeUnit.SECONDS)//读取连接超时时间 15秒
            .addInterceptor(HeadInterceptor())//自定义头部参数拦截器 ，看需求 不要可以删除
            .addInterceptor(LogInterceptor())//添加框架中的Log拦截器 强烈建议添加
            .sslSocketFactory(sslParams.sSLSocketFactory, sslParams.trustManager) //添加信任证书
            .hostnameVerifier { hostname, session -> true } //忽略host验证
    }
}

```