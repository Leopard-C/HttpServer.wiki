`HttpServer`由`Router`(路由管理器)统一管理所有`Route`(路由)，路由分为两类：

+ `静态路由`: 路径固定，如 `/index`，`/api/User/GetInfo`
+ `正则路由`: 路径中包含正则表达式，如`/api/User/([_0-9a-zA-Z]+)`

关于`Route`的使用说明如下：

## 1. `Route`

### 1.1 公有成员变量

```cpp
/** 支持的HTTP请求方法(如果支持多种方法，使用或运算，如 HttpMethod::kGET | HttpMethod::kPOST) */
int methods = HttpMethod::kNotSupport;

/** 路由ID，由`router`生成 */
uint64_t id;

/** 程序运行期间命中该路由的次数 */
std::atomic_uint64_t hit_count{0};

/** 路径 */
std::string path;

/** 描述信息 */
std::string description;

/** 配置信息(可以用于请求拦截器中，如是否需要鉴权) */
std::map<std::string, std::string> configuration;
```

### 1.2 私有成员变量

```cpp
/** 该路由的回调函数 */
ResponseCallback response_callback_;
ResponseJsonCallback response_json_callback_;
```

其中回调函数签名如下：

```cpp
using ResponseCallback = std::function<void(Request&, Response&)>;
using ResponseJsonCallback = std::function<void(Request&, Json::Value&)>;
```

二者定义其一即可。

### 1.3 派生类

```cpp
/* 静态路由 */
class StaticRoute : public Route;

/* 正则路由 */
class RegexRoute : public Route;
```

## 2. `Router`

TODO...

### 2.1 添加静态路由

### 2.2 添加正则路由

### 2.3 设置无效路由回调函数

### 2.4 设置无效方法(HttpMethod)回调函数
