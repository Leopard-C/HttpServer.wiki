`HttpServer`的构造函数如下：

```cpp
HttpServer(const HttpServerConfig& config);
```

需要传递一个`HttpServerConfig`参数，即服务器配置。

## 1. 配置项

### 1.1 工作线程数量

初始化服务器时确定，运行期间不能修改。线程数量越多，支持越高的并发请求。

```cpp
unsigned int num_threads() const { return num_threads_; }
void set_num_threads(unsigned int num_threads) { num_threads_ = num_threads; }
```

### 1.2 IP地址

默认值`0.0.0.0`

```cpp
const std::string& ip() const { return ip_; }
void set_ip(const std::string& ip) { ip_ = ip; }
```

### 1.3 端口

默认值`8099`

```cpp
unsigned int port() const { return port_; }
void set_port(unsigned int port) { port_ = port; }
```

### 1.4 TCP超时时间(keep-alive)

单位`ms`，默认值`15000`，即`15秒`

设为`0`表示无超时设置。

如何客户端指定了`keep-alive`，且指定超时时间内没有再次发起请求，服务器端将主动断开连接。

```cpp
unsigned int tcp_stream_timeout_ms() const { return tcp_stream_timeout_ms_; }
void set_tcp_stream_timeout_ms(unsigned int timeout_ms) { tcp_stream_timeout_ms_ = timeout_ms; }
```

### 1.5 请求体(body)大小限制

单位`byte`，默认值`1024 * 1024 * 11`，即`11MB`

如果请求体大小超过该值，将响应`413 (body limit exceeded)`状态码。

```cpp
uint64_t body_limit() const { return body_limit_; }
void set_body_limit(uint64_t body_limit) { body_limit_ = body_limit; }
```

### 1.6 xxh64哈希算法种子值

默认值`0xfffffff`

```cpp
uint64_t xxh64_seed() const { return xxh64_seed_; }
void set_xxh64_seed(uint64_t seed) { xxh64_seed_ = seed; }
```

### 1.7 服务器版本号

默认值`1.0.0`

```cpp
const std::string& version() const { return version_; }
void set_version(const std::string& version) { version_ = version; }
```

### 1.8 日志记录请求(ACCESS)时的详细程度

默认值`false`

建议正式环境设为`false`，开发时有必要才设为`true`。

```cpp
bool log_access_verbose() const { return log_access_verbose_; }
void set_log_access_verbose(bool verbose) { log_access_verbose_ = verbose; }
```

## 2. 从配置文件读取

```cpp
int main() {
    // ...

    // 初始化HTTP服务器
    HttpServerConfig server_config;
    if (!server_config.ReadFromFile(HttpServer::GetBinDir() + "../config/server.json")) {
        return 1;
    }
    HttpServer svr(server_config);

    // ...
}
```

JSON格式配置文件如下：

```json
{
    "ip": "0.0.0.0",
    "port": 8099,
    "num_threads": 4,
    "xxh64_seed": 1001,
    "version": "1.0.0",
    "tcp_stream_timeout_ms": 15000,
    "body_limit": 11534334,
    "log_access_verbose": true
}
```