本框架的网络请求是基于RxHttp封装的，使用时 需要在Application中初始化

```gradle
open class App: Application(){
   
   override fun onCreate() {
        super.onCreate()
        MvvmHelper.init(this,BuildConfig.DEBUG)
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
     * 请求配置自定义 有很多配置，可以看 RxHttp[https://github.com/liujingxing/rxhttp] 文档
     * @return OkHttpClient.Builder
     */
    private fun getDefaultOkHttpClient():  OkHttpClient.Builder {
        val sslParams = HttpsUtils.getSslSocketFactory()
        return OkHttpClient.Builder()
            //使用CookieStore对象磁盘缓存,自动管理cookie 玩安卓自动登录验证
            .cookieJar(CookieStore(File(appContext.externalCacheDir, "RxHttpCookie")))
            .connectTimeout(15, TimeUnit.SECONDS)//读取连接超时时间 15秒
            .readTimeout(15, TimeUnit.SECONDS)
            .writeTimeout(15, TimeUnit.SECONDS)
            .addInterceptor(HeadInterceptor())//自定义头部参数拦截器
            .addInterceptor(LogInterceptor())//添加Log拦截器
            .sslSocketFactory(sslParams.sSLSocketFactory, sslParams.trustManager) //添加信任证书
            .hostnameVerifier { hostname, session -> true } //忽略host验证
    }
}

```