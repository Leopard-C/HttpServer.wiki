`HttpServer`构造函数签名如下：

```cpp
HttpServer(const HttpServerConfig& config, std::shared_ptr<ILogger> logger = nullptr);
```

参数`config`为服务器配置，参数`logger`为日志记录器。

支持硬编码配置，或从json格式的配置文件读取。

## 1. 配置项

### 1.1 工作线程数量

指定一个范围，根据实时请求数量自动调整线程数量。

```cpp
// 最小线程数量
unsigned int min_num_threads() const;
void set_min_num_threads(unsigned int num_threads);

// 最大线程数量
unsigned int max_num_threads() const;
void set_max_num_threads(unsigned int num_threads);
```

### 1.2 绑定地址

支持绑定多个地址。

```cpp
const std::vector<Endpoint>& endpoints() const { return endpoints_; }
std::vector<Endpoint>& endpoints() { return endpoints_; }
void add_endpoint(const Endpoint& endpoint) { endpoints_.push_back(endpoint); }
void add_endpoint(const std::string& ip, unsigned short port, bool reuse_address = true) { endpoints_.emplace_back(ip, port, reuse_address); }
```

例如绑定两个地址：

```shell
config.add_endpoint("0.0.0.0", 8098, true);
config.add_endpoint("0.0.0.0", 8099, true);
```

### 1.3 TCP超时时间(keep-alive)

单位`ms`，默认值`15000`，即`15秒`

设为`0`表示无超时设置。

如何客户端指定了`keep-alive`，且指定超时时间内没有再次发起请求，服务器端将主动断开连接。

```cpp
unsigned int tcp_stream_timeout_ms() const;
void set_tcp_stream_timeout_ms(unsigned int timeout_ms);
```

### 1.4 请求体(body)大小限制

单位`byte`，默认值`1024 * 1024 * 11`，即`11MB`

如果请求体大小超过该值，将响应`413 (body limit exceeded)`状态码。

```cpp
uint64_t body_limit() const;
void set_body_limit(uint64_t body_limit);
```

### 1.5 服务器版本号

默认值`1.0.0`

```cpp
const std::string& version() const;
void set_version(const std::string& version);
```

### 1.6 是否记录用户请求

默认值`true`

```cpp
bool log_access() const;
void set_log_access(bool log_access);
```

```txt
# 日志示例
2024-04-08 18:13:56.633 [INF] ACCESS "POST /api/User/Login" -- 192.168.0.233 -- 200 21 31us
```

### 1.7 日志记录请求(ACCESS)时的详细程度

默认值`false`

建议正式环境设为`false`，开发时有必要才设为`true`。

```cpp
bool log_access_verbose() const;
void set_log_access_verbose(bool verbose);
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
    "min_num_threads": 2,
    "max_num_threads": 16,
    "version": "1.0.0",
    "tcp_stream_timeout_ms": 15000,
    "body_limit": 11534334,
    "log_access": true,
    "log_access_verbose": false,
    "endpoints": [
        {
            "ip": "0.0.0.0",
            "port": 8098,
            "reuse_address": true
        },
        {
            "ip": "0.0.0.0",
            "port": 8099,
            "reuse_address": true
        }
    ]
}
```

## END
