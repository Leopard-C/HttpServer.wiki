## 1. 启动服务器

```cpp
svr->Start();  // 同步启动，当前线程阻塞

svr->StartAsync();  // 异步启动
```

## 2. 停止服务器

```cpp
svr->Stop();  // 同步停止，当前线程阻塞

svr->StopAsync();  // 异步停止
```

例如，可以注册一个路由，用于关闭服务器。

```cpp
router->AddStaticRoute("/server/stop", HttpMethod::kPOST, [](Request& req, Response& res){
    req.svr()->StopAsync();
    res.SetStringBody("OK");
}, "停止HTTP服务器", { {"Authorization", "1"} });
```

<font color="red">注意：请勿在路由回调函数中调用`HttpServer::Stop()`，应该调用`HttpServer::StopAsync()`</font>。否则会打印如下警告内容：

```text
DO NOT CALL HttpServer::Stop() or HttpServer::WaitForStop() in worker thread(id=2228).
Use HttpServer::StopAsync() instead.
```
