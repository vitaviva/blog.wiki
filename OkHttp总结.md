1. Call是接口，实现类是RealCall

1. execute方法在当前线程同步不执行;异步方法会构造一个AsyncCall（Runnable），放到线程池执行，然后回调callback

1. 无论同步还是异步，都是执行getResponseWithInterceptorChain，主要的拦截器：
    1.  RetryAndFollowUpInterceptor
        用来实现连接失败的重试和重定向

    1.  BridgeInterceptor
      用来修改请求和响应的 header 信息

    1. CacheInterceptor
     用来实现响应缓存。比如获取到的 Response 带有 Date，Expires，Last-Modified，Etag 等 header，表示该 Response 可以缓存一定的时间，下次请求就可以不需要发往服务端，直接拿缓存的

     1. ConnectInterceptor
     用来打开到服务端的连接。其实是调用了 StreamAllocation 的newStream 方法来打开连接的。建联的 TCP 握手，TLS 握手都发生该阶段。过了这个阶段，和服务端的 socket 连接打通

     1. CallServerInterceptor
     用来发起请求并且得到响应。上一个阶段已经握手成功，HttpStream 流已经打开，所以这个阶段把 Request 的请求信息传入流中，并且从流中读取数据封装成 Response 返回

