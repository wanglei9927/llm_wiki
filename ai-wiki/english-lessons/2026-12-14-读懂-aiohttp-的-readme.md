# 30 分钟读文档 · 读懂 aiohttp 的 README

> 今天读：aiohttp —— 一个异步（async）的 HTTP 客户端/服务器框架。
> 素材出处：https://github.com/aio-libs/aiohttp

---

## 一、生词（5 个）

### 1. async · /ˈeɪsɪŋk/ · 形容词
**释义**：异步的（async = asynchronous 的缩写）
- 英文例句：Async http client/server framework.
- 中文例句：用**异步**的方式发请求。
- 记忆技巧：async = asynchronous 的缩写，a（不）+ syn（同时）+ chronous（时间）→ 不要求「同时」的 = 异步。编程里 async 指「不等结果、可以同时干别的」。

### 2. await · /əˈweɪt/ · 动词
**释义**：等待（Python 异步关键字）
- 英文例句：`html = await response.text()`
- 中文例句：**await** 这个结果出来。
- 记忆技巧：a（加强）+ wait（等）→ 等待。Python 里 await 写在异步调用前，表示「在这里等这个结果」。和 async 成对出现。

### 3. server · /ˈsɜːrvər/ · 名词
**释义**：服务器
- 英文例句：Both client and **server** side of HTTP protocol.
- 中文例句：这个**服务器**跑在 8080 端口。
- 记忆技巧：serve（服务）+ -er（…者）→ 提供服务的东西 = 服务器。client（客户端）的对立面。client + server = 客户端 + 服务器。

### 4. middleware · /ˈmɪdlwer/ · 名词
**释义**：中间件（请求到达应用前/后经过的「中间层」）
- 英文例句：Web-server with **middleware** and pluggable routing.
- 中文例句：加一个**中间件**来记录日志。
- 记忆技巧：middle（中间）+ ware（软件，如 software）→ 中间的软件 = 中间件。web 框架里 middleware 在请求和响应之间「插一脚」做处理。

### 5. binary · /ˈbaɪnəri/ · 形容词 / 名词
**释义**：二进制的（binary data = 二进制数据）
- 英文例句：`elif msg.type == web.WSMsgType.binary:`
- 中文例句：发送一段**二进制**数据。
- 记忆技巧：bi（二）+ nary → 由「0 和 1」两个状态组成的 = 二进制的。文档里 binary 常和 text（文本）对照：text 是人读的，binary 是机器读的（图片/文件）。

---

## 二、长难句拆解（2 句）

### 句 1
> aiohttp supports both client and server Web-Sockets out-of-the-box and avoids Callback Hell.

- 主干：aiohttp supports ... Web-Sockets.（aiohttp 支持 Web-Socket）
- both client and server —— 客户端和服务器两端都支持
- 关键短语：**out-of-the-box** = 开箱即用（不用额外配置就能用）
- and avoids Callback Hell —— 并且避开了「回调地狱」
- 全句翻译：aiohttp 开箱即用地同时支持客户端和服务器的 Web-Socket，并且避开了「回调地狱」。

### 句 2
> aiohttp provides a web-server with middleware and pluggable routing.

- 主干：aiohttp provides a web-server.（aiohttp 提供了一个 web 服务器）
- with middleware —— 带中间件
- and pluggable routing —— 和可插拔的路由（pluggable = 可插拔、可替换的；routing = 把 URL 映射到处理函数）
- 全句翻译：aiohttp 提供了一个带中间件和可插拔路由的 web 服务器。

---

## 三、练习（3 道）

1. 填空：Async http ______/server framework.（提示：客户端）
2. 翻译成中文：Supports both client and server Web-Sockets out-of-the-box.
3. 找主旨：这篇 README 主要想告诉你什么？（单选）
   A. aiohttp 很慢、只能发请求
   B. aiohttp 是个异步 HTTP 客户端/服务器框架，支持 WebSocket、中间件、路由
   C. aiohttp 只能做网页爬虫

---

## 四、小测验（3 道，答案见文末）

1. "async" 是哪个词的缩写、什么意思？
2. "out-of-the-box" 是什么意思？
3. "middleware" 的中文意思是？

---

## 答案
- 练习：1. client  2. 开箱即用地同时支持客户端和服务器的 Web-Socket。  3. B
- 测验：1. asynchronous（异步的）  2. 开箱即用（不用额外配置）  3. 中间件

> 来源：https://github.com/aio-libs/aiohttp
