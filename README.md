# Autumn Framework

<p align="center">
  <img src="https://img.shields.io/badge/language-Slime-blue.svg" alt="Language">
  <img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License">
  <img src="https://img.shields.io/badge/version-1.0.0-orange.svg" alt="Version">
</p>

**Autumn** 是一个为 Slime 编程语言设计的轻量级 Web 应用框架，提供了类似 Spring Boot 的开发体验。

## 🌟 项目亮点

- 🚀 **完整的 Web 框架**：从 HTTP 服务器到 WebSocket，一应俱全
- 🎯 **Spring Boot 风格**：熟悉的依赖注入和 AOP 编程模式
- 📦 **模块化设计**：6 大核心模块，按需引入
- ⚡ **高性能**：基于 Slime 语言，编译到原生代码
- 🛠️ **开箱即用**：丰富的中间件和工具类

## � 目录

- [项目亮点](#-项目亮点)
- [模块列表](#-模块列表)
- [快速开始](#-快速开始)
- [编译示例](#-编译示例)
- [核心特性](#-核心特性)
- [代码统计](#-代码统计)
- [设计理念](#-设计理念)
- [贡献指南](#-贡献指南)
- [许可证](#-许可证)

## �📦 模块列表

### 1. **core.sm** - 核心依赖注入框架
- **Container**: 依赖注入容器，管理组件生命周期
- **ComponentContext**: 组件上下文管理
- **EventDispatcher**: 事件分发系统
- **ResourceManager**: 资源管理器

### 2. **web.sm** - Web 应用框架
完整 Web 框架，包含以下功能：

#### HTTP 基础结构
- **HTTP 方法常量**: GET, POST, PUT, DELETE
- **HTTP 状态码**: 200, 201, 400, 404, 500 等
- **核心结构体**:
  - `HttpRequest`: HTTP 请求 (method, path, query_string, protocol, body)
  - `HttpResponse`: HTTP 响应 (status_code, status_text, body, content_type)
  - `Route`: 路由信息 (path, method, handler, active)
  - `Cookie`: Cookie 管理 (name, value, max_age)
  - `Session`: 会话管理 (id, data, expires_at)
  - `ServerConfig`: 服务器配置 (host, port, max_connections, keep_alive)

#### 控制器系统
- **Controller**: 基础控制器
  - `handle_get()`, `handle_post()`, `handle_put()`, `handle_delete()`
- **RestController**: RESTful API 控制器
  - `list()`, `show()`, `create()`, `update()`, `destroy()`

#### 路由系统
- **Router**: 路由器
  - `add_get()`, `add_post()`, `add_put()`, `add_delete()`
  - `find_route()`: 路由匹配
  - `remove_route()`: 移除路由
- **RouteGroup**: 路由组
  - `set_prefix()`: 设置路由前缀
  - `add_route()`: 添加分组路由

#### 中间件系统
- **Middleware**: 基础中间件
  - `before()`: 请求预处理
  - `after()`: 响应后处理
- **CorsMiddleware**: CORS 跨域支持
- **AuthMiddleware**: 身份认证
  - `validate_token()`: Token 验证
- **LoggingMiddleware**: 请求日志
- **RateLimitMiddleware**: 请求限流
  - `check_limit()`: 检查访问频率

#### 过滤器系统
- **RequestFilter**: 请求过滤器
- **ResponseFilter**: 响应过滤器

#### HTTP 服务器
- **HttpServer**: HTTP 服务器
  - `bind()`, `listen()`, `start()`, `stop()`
  - `send_response()`: 发送响应
  - `is_running()`: 检查运行状态
- **HttpsServer**: HTTPS 服务器
  - `load_certificate()`: 加载 SSL 证书

#### Web 应用上下文
- **WebApplicationContext**: 应用上下文
  - `set_host()`, `set_port()`: 配置服务器
  - `get_port()`: 获取端口
  - `add_controller()`: 添加控制器
  - `add_middleware()`: 添加中间件
  - `start()`, `stop()`: 启动/停止应用

#### 响应构建器
- **ResponseBuilder**: 流式响应构建
  - `status()`: 设置状态码
  - `body()`, `json()`, `html()`: 设置响应体
  - `build()`: 构建响应

#### 静态文件服务
- **StaticFileHandler**: 静态文件托管
  - `set_root()`: 设置根目录
  - `serve_file()`: 提供文件服务
  - `get_content_type()`: 获取 MIME 类型

#### Session 管理
- **SessionManager**: 会话管理器
  - `create_session()`: 创建会话
  - `get_session()`: 获取会话
  - `destroy_session()`: 销毁会话

#### WebSocket 支持
- **WebSocketConnection**: WebSocket 连接
  - `send()`, `receive()`: 消息收发
  - `close()`: 关闭连接
  - `is_connected()`: 检查连接状态
- **WebSocketHandler**: WebSocket 事件处理
  - `on_connect()`, `on_message()`, `on_disconnect()`

**统计**: 6 个结构体, 20 个类, 9 个常量, 559 行代码

### 3. **http.sm** - HTTP 客户端
- **HttpClient**: HTTP 请求客户端
  - `get()`, `post()`, `put()`, `delete()`: HTTP 方法
  - `send()`: 发送请求
- **HttpRequestBuilder**: 请求构建器

### 4. **log.sm** - 日志系统
- **Logger**: 日志记录器
  - `debug()`, `info()`, `warn()`, `error()`: 日志级别
- **LoggerFactory**: 日志工厂
- **FileAppender**, **ConsoleAppender**: 日志输出器

### 5. **punto.sm** - 面向切面编程 (AOP)
- **Aspect**: 切面定义
- **Pointcut**: 切入点
- **Advice**: 通知 (before, after, around)
- **JoinPoint**: 连接点

### 6. **inverse.sm** - 控制反转 (IoC)
- **BeanFactory**: Bean 工厂
- **ApplicationContext**: 应用上下文
- **BeanDefinition**: Bean 定义
- **PropertyResolver**: 属性解析器

## 🚀 快速开始

### 完整 Web 应用示例

```slime
fn main() {
    // 1. 创建 Web 应用
    let app: WebApplicationContext = WebApplicationContext();
    app.set_host("0.0.0.0");
    app.set_port(8080);
    
    // 2. 创建路由器
    let router: Router = Router();
    router.add_get("/", "index_handler");
    router.add_get("/api/health", "health_check");
    
    // 3. 创建 API 路由组
    let api_group: RouteGroup = RouteGroup();
    api_group.set_prefix("/api/v1");
    api_group.add_route("/users", HTTP_GET, "list_users");
    api_group.add_route("/users", HTTP_POST, "create_user");
    
    // 4. 添加中间件链
    app.add_middleware("LoggingMiddleware");
    app.add_middleware("CorsMiddleware");
    app.add_middleware("AuthMiddleware");
    app.add_middleware("RateLimitMiddleware");
    
    // 5. 配置静态文件服务
    let static_handler: StaticFileHandler = StaticFileHandler();
    static_handler.set_root("/var/www/static");
    
    // 6. 启动服务器
    let server: HttpServer = HttpServer();
    server.bind("0.0.0.0", 8080);
    server.start();
    
    print("[Web] 应用启动成功!");
}
```

### RESTful API 示例

```slime
fn demo_rest_api() {
    // 创建 REST 控制器
    let rest: RestController = RestController();
    
    // GET /api/users - 列表
    let list_response: HttpResponse = rest.list(request);
    
    // GET /api/users/:id - 详情
    let show_response: HttpResponse = rest.show(request, "123");
    
    // POST /api/users - 创建
    let create_response: HttpResponse = rest.create(request);
    
    // PUT /api/users/:id - 更新
    let update_response: HttpResponse = rest.update(request, "123");
    
    // DELETE /api/users/:id - 删除
    let delete_response: HttpResponse = rest.destroy(request, "123");
}
```

### 中间件使用示例

```slime
fn demo_middleware() {
    // CORS 中间件
    let cors: CorsMiddleware = CorsMiddleware();
    let processed_request: HttpRequest = cors.before(request);
    let processed_response: HttpResponse = cors.after(response);
    
    // 认证中间件
    let auth: AuthMiddleware = AuthMiddleware();
    let is_valid: bool = auth.validate_token("jwt_token");
    
    // 日志中间件
    let logger: LoggingMiddleware = LoggingMiddleware();
    
    // 限流中间件
    let rate_limit: RateLimitMiddleware = RateLimitMiddleware();
    let can_proceed: bool = rate_limit.check_limit("192.168.1.1");
}
```

### 响应构建示例

```slime
fn demo_response_builder() {
    // JSON 响应
    let builder1: ResponseBuilder = ResponseBuilder();
    let json_response: HttpResponse = builder1
        .status(STATUS_OK)
        .json("{\"message\": \"success\"}")
        .build();
    
    // HTML 响应
    let builder2: ResponseBuilder = ResponseBuilder();
    let html_response: HttpResponse = builder2
        .status(STATUS_OK)
        .html("<h1>Hello World</h1>")
        .build();
    
    // 错误响应
    let builder3: ResponseBuilder = ResponseBuilder();
    let error_response: HttpResponse = builder3
        .status(STATUS_NOT_FOUND)
        .body("Resource not found")
        .build();
}
```

### WebSocket 示例

```slime
fn demo_websocket() {
    // 创建 WebSocket 处理器
    let ws_handler: WebSocketHandler = WebSocketHandler();
    let conn: WebSocketConnection = WebSocketConnection();
    
    // 连接事件
    ws_handler.on_connect(conn);
    
    // 发送消息
    conn.send("Hello from server");
    
    // 接收消息
    let message: str = conn.receive();
    ws_handler.on_message(conn, message);
    
    // 关闭连接
    conn.close();
    ws_handler.on_disconnect(conn);
}
```

## 📝 编译示例

```bash
# 编译所有模块
slimec Autumn/core.sm -o Autumn/core.asm
slimec Autumn/web.sm -o Autumn/web.asm
slimec Autumn/http.sm -o Autumn/http.asm
slimec Autumn/log.sm -o Autumn/log.asm
slimec Autumn/punto.sm -o Autumn/punto.asm
slimec Autumn/inverse.sm -o Autumn/inverse.asm

# 编译演示程序
slimec Autumn/web_demo.sm -o Autumn/web_demo.asm
```

## ✨ 核心特性

### Web 框架特性
- ✅ **完整的 HTTP 支持**: GET/POST/PUT/DELETE 方法
- ✅ **RESTful API**: 符合 REST 规范的控制器
- ✅ **路由系统**: 动态路由和路由组
- ✅ **中间件链**: CORS/Auth/Logging/RateLimit
- ✅ **过滤器**: 请求/响应过滤器
- ✅ **HTTP/HTTPS**: 双协议支持
- ✅ **静态文件**: 静态资源托管
- ✅ **Session 管理**: 会话创建和管理
- ✅ **WebSocket**: 实时双向通信
- ✅ **响应构建器**: 流式 API 设计

### 框架特性
- ✅ **依赖注入**: 类似 Spring 的 IoC 容器
- ✅ **AOP 支持**: 切面编程
- ✅ **日志系统**: 多级别日志
- ✅ **HTTP 客户端**: 请求发送
- ✅ **事件系统**: 事件分发

## 📊 代码统计

| 模块 | 行数 | 结构体 | 类 | 说明 |
|------|------|--------|-----|------|
| core.sm | 88 | 4 | 4 | 核心依赖注入 |
| **web.sm** | **559** | **6** | **20** | **完整 Web 框架** |
| http.sm | 101 | 3 | 2 | HTTP 客户端 |
| log.sm | 113 | 1 | 5 | 日志系统 |
| punto.sm | 102 | 4 | 4 | AOP 切面 |
| inverse.sm | 148 | 4 | 4 | IoC 容器 |
| **总计** | **1111** | **22** | **39** | **6 个模块** |

## 🎯 设计理念

- **类 Spring Boot**: 借鉴 Spring Boot 的设计思想
- **轻量级**: 无重依赖，易于理解
- **模块化**: 各模块独立，按需使用
- **类型安全**: 充分利用 Slime 的类型系统
- **易于使用**: 简洁的 API 设计

## 🤝 贡献指南

欢迎贡献代码！请遵循以下步骤：

1. Fork 本项目
2. 创建特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 提交 Pull Request

## 📞 联系方式

- Gitee: [https://gitee.com/CHENshidi__2020/autumn-framework](https://gitee.com/CHENshidi__2020/autumn-framework)
- Issues: [提交问题](https://gitee.com/CHENshidi__2020/autumn-framework/issues)

## 📚 运行演示

```bash
# 编译并查看 Web 框架功能演示
slimec Autumn/web_demo.sm -o Autumn/web_demo.asm
nasm -felf64 Autumn/web_demo.asm -o web_demo.o
ld -o web_demo web_demo.o
./web_demo
```

演示程序将展示 Web 框架的所有 11 大功能模块！

---

<p align="center">
  Made with ❤️ for Slime Language
</p>

## 📜 许可证

MIT License

Copyright (c) 2026 Autumn Framework

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
