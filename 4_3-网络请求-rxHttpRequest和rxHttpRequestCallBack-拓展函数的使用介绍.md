*由上2节介绍可以看到，请求是在 `rxHttpRequest` 和 `rxHttpRequestCallBack` 函数内发起的*


```gradle
rxHttpRequest {
    onRequest = {
        loginData.value = UserRepository.login(phoneNumber, password).await()
    }
    loadingType = LoadingType.LOADING_DIALOG //选传 默认为 LoadingType.LOADING_NULL
    loadingMessage = "正在登录中....." // 选传
    requestCode = NetUrl.LOGIN // 选传，如果要判断接口错误业务的话必传
}
```

```gradle
rxHttpRequestCallBack{
    onRequest = {
        iAwaitLiveData?.value = UserRepository.login(phoneNumber, password).await()
    }
    loadingType = LoadingType.LOADING_DIALOG //选传 默认为 LoadingType.LOADING_NULL
    loadingMessage = "正在登录中....." // 选传
    requestCode = NetUrl.LOGIN // 选传，如果要判断接口错误业务的话必传
}
```

可以看到有共同的字段 `onRequest ` `loadingType `  `loadingMessage ` `requestCode `

### `onRequest`:
这是相当于一个协程作用域函数，我们可以将请求操作都放在这里去写，还可以写多个串行请求 与 并行请求 

***

### `loadingType`:

这是一个标记，意思是说，你在请求时 是否需要 显示弹窗，或者整个界面显示加载布局，或者说这是一个静默请求 什么都页面交互都没有

具体源码介绍：
```
@IntDef(LoadingType.LOADING_NULL, LoadingType.LOADING_DIALOG, LoadingType.LOADING_XML,LoadingType.LOADING_CUSTOM)
@Retention(AnnotationRetention.SOURCE)
annotation class LoadingType {
    companion object {
        //请求时不需要Loading
        const val LOADING_NULL = 0
        //请求时弹出 通用Dialog弹窗Loading
        const val LOADING_DIALOG = 1
        //请求时 界面 Loading Error Empty
        const val LOADING_XML = 2
        //请求时弹出 Loading-自定义 在 fragment/activity 使用时需要重写 showCustomLoading dismissCustomLoading 方法
        const val LOADING_CUSTOM = 3
    }
}
```
***

### `loadingMessage` :

请求时，如果`loadingType` 是弹窗类型 `LOADING_DIALOG` ，那么可以传入指定的弹窗内容，注意只能用于 `LOADING_DIALOG` ， 其他`loadingType`不生效

***

### `requestCode` :

目前请求 成功和错误是分离的，所有的请求错误都是统一处理，会回调在`onRequestError`方法，默认执行吐司错误消息。所以，如果你要处理某些接口的错误业务的话，这时就需要一个值去判断到底是哪个请求失败了，可以传入这个请求参数做区分

***

### `isRefreshRequest` :

是否是刷新请求，做列表分页功能配合框架封装的拓展函数使用，一般请求用不到的，







