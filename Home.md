# Http Server Wiki

<p align="center">
  <img alt="C++11" src="https://img.shields.io/badge/Language-C++11-brightgreen" />
  <img alt="Boost" src="https://img.shields.io/badge/Boost->=1.73.0-brightgreen" />
  <img alt="Windows& Linux" src="https://img.shields.io/badge/platform-windows%20%7C%20linux-brightgreen" />
  <img alt="MIT-License" src="https://img.shields.io/badge/License-MIT-blue" />
  <a href="https://github.com/Leopard-C/HttpServer/wiki"><img src="https://img.shields.io/badge/Documentation-Wiki-brightgreen" /></a>
</p>

基于 `Boost.Beast` 实现的跨平台、高性能的HTTP服务器。

## 内部处理流程

![HttpServer](assets/HttpServer.drawio.png)

## Wiki目录

+ 编译`HttpServer`静态库
    + Windows平台
    + Linux平台
+ 如何使用
    + 配置日志
    + 初始化HTTP服务器
    + 配置路由
    + 请求拦截器(可选)
    + 响应拦截器(可选)
    + 启动、停止服务器
+ 关于`server-assistant.py`脚本
