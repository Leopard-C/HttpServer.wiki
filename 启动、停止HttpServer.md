## 1. 启动服务器

调用`Start()`方法，当前线程将阻塞。

```cpp
if (svr->Listen()) {
    svr->Start();
}
```

## 2. 停止服务器

调用`Stop()`方法，当前线程`不会`阻塞。

```cpp
if (!svr->Stopped()) {
    svr->Stop();
}
```

例如，可以注册一个路由，用于关闭服务器。

```cpp
router->AddStaticRoute("/server/stop", HttpMethod::kPOST, [](Request& req, Response& res){
    req.svr()->Stop();
    res.SetStringBody("OK");
}, "停止HTTP服务器", { {"Authorization", "1"} });
```
