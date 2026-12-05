# 30 分钟读文档 · 读懂 HTTPX 的 README

> 今天读：HTTPX —— 新一代 Python HTTP 客户端库。
> 素材出处：https://github.com/encode/httpx

---

## 一、生词（5 个）

### 1. request · /rɪˈkwest/ · 名词 / 动词
**释义**：请求
- 英文例句：Sending a **request**... HTTPX can make **requests** directly.
- 中文例句：浏览器向服务器发了一个**请求**。
- 记忆技巧：re（再次）+ quest（寻求）→ 去「寻求」资源 = 请求。HTTP 里 request（请求）和 response（响应）是一对，一起记。

### 2. response · /rɪˈspɑːns/ · 名词
**释义**：响应、回应
- 英文例句：Unicode **Response** Bodies.
- 中文例句：服务器返回了一个**响应**。
- 记忆技巧：respond（回应）+ -se → 名词形式 response。和 request 配对：你 request（请求），服务器 response（响应）。

### 3. support · /səˈpɔːrt/ · 名词 / 动词
**释义**：支持
- 英文例句：HTTP/1.1 and HTTP/2 **support**; async **support**.
- 中文例句：这个库**支持** HTTP/2。
- 记忆技巧：sup（下面）+ port（扛）→ 在下面「扛着」= 支持。文档里 support 常指「（这个功能）是否支持」。

### 4. client · /ˈklaɪənt/ · 名词
**释义**：客户端
- 英文例句：HTTPX is a fully featured HTTP **client** library.
- 中文例句：这个**客户端**能发请求。
- 记忆技巧：client 原义「客户」——网络里「发出请求的那一方」叫客户端。和 server（服务器）配对记。

### 5. optional · /ˈɑːpʃənl/ · 形容词
**释义**：可选的
- 英文例句：The command line client is an **optional** dependency.
- 中文例句：这个参数是**可选的**。
- 记忆技巧：option（选项）+ -al（形容词后缀）→ 有选项的、可选的。文档里 optional 常指「可以不装/可以不填」。

---

## 二、长难句拆解（2 句）

### 句 1
> HTTPX is a fully featured HTTP client library for Python 3.

- 主干：HTTPX is a ... library.（HTTPX 是一个库）
- 修饰：fully featured —— 功能齐全的（fully = 完全地，featured = 有…功能的）
- 后置：for Python 3 —— 面向 Python 3 的
- 全句翻译：HTTPX 是一个功能齐全的、面向 Python 3 的 HTTP 客户端库。

### 句 2
> HTTPX builds on the well-established usability of requests, and gives you a broadly requests-compatible API.

- 主干：HTTPX builds on ... and gives you ...（HTTPX 建立在……之上，并给你……）
- 关键短语：**build on** = 建立在…之上（基于某样东西）
- well-established usability of requests —— requests 早已成熟的易用性（well-established = 确立已久的、成熟的）
- requests-compatible API —— 与 requests 兼容的 API（compatible = 兼容的）
- 全句翻译：HTTPX 建立在 requests 成熟的易用性之上，并给你一个与 requests 大体兼容的 API。

---

## 三、练习（3 道）

1. 填空：HTTPX is a fully featured HTTP ______ library.（提示：客户端）
2. 翻译成中文：The command line client is an optional dependency.
3. 找主旨：这篇 README 主要想告诉你什么？（单选）
   A. HTTPX 很慢、不支持 HTTP/2
   B. HTTPX 是个新一代 HTTP 客户端库，介绍它的特点、怎么装、怎么用
   C. HTTPX 只能当命令行工具

---

## 四、小测验（3 道，答案见文末）

1. "request" 和 "response" 分别是什么意思？
2. "build on" 是什么意思？
3. "optional" 的构词是？（词根 + 后缀）

---

## 答案
- 练习：1. client  2. 命令行客户端是一个可选依赖。  3. B
- 测验：1. 请求 / 响应  2. 建立在…之上  3. option（选项）+ -al（形容词后缀）

> 来源：https://github.com/encode/httpx
