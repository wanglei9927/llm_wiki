# 30 分钟读文档 · 读懂 Celery 的 README

> 今天读：Celery —— 一个 Python 分布式任务队列（task queue）。
> 素材出处：https://github.com/celery/celery

---

## 一、生词（5 个）

### 1. task · /tæsk/ · 名词
**释义**：任务（要完成的一件工作）
- 英文例句：A task queue's input is a unit of work, called a **task**.
- 中文例句：这个脚本执行一个**任务**。
- 记忆技巧：task = 任务。编程里 task 是「要执行的一件工作」，task queue 就是「排着队等执行的任务清单」。

### 2. queue · /kjuː/ · 名词 / 动词
**释义**：队列
- 英文例句：Task **queues** are used as a mechanism to distribute work.
- 中文例句：消息进入**队列**等待处理。
- 记忆技巧：queue 发音和字母 Q 一样，就是「排队的队伍」。编程里 queue = 先进先出的队列，消息排队等待处理。

### 3. distribute · /dɪˈstrɪbjuːt/ · 动词
**释义**：分发、分布（把工作分给多个地方）
- 英文例句：**Distribute** work across threads or machines.
- 中文例句：把任务**分发**给多台机器。
- 记忆技巧：dis（分开）+ tribute（给）→ 分开给 = 分发。distribute 就是「把东西分发给多个接收方」，distribution（名词）同理。

### 4. worker · /ˈwɜːrkər/ · 名词
**释义**：工作进程（专门干活的那个程序）
- 英文例句：Dedicated **worker** processes constantly monitor the queue.
- 中文例句：**worker** 进程从队列里取任务来执行。
- 记忆技巧：work（工作）+ -er（…的人/物）→ 干活的 = worker。在任务队列里，worker 是「真正执行任务的进程」，与「发任务的 client」相对。

### 5. broker · /ˈbroʊkər/ · 名词
**释义**：消息代理（中间人）
- 英文例句：Using a **broker** to mediate between clients and workers.
- 中文例句：RabbitMQ 是一个常见的**消息代理**。
- 记忆技巧：broker 原义「经纪人、中间人」。编程里 broker 是「在 client 和 worker 之间传话的中间人」，负责接收任务消息、再派给 worker。

---

## 二、长难句拆解（2 句）

### 句 1
> Task queues are used as a mechanism to distribute work across threads or machines.

- 主干：Task queues are used as a mechanism.（任务队列被用作一种机制）
- 关键结构：**be used as ...** = 被用作……
- to distribute work —— 用于分发工作
- across threads or machines —— 跨线程或跨机器
- 全句翻译：任务队列被用作一种机制，把工作分发到不同的线程或机器上。

### 句 2
> Celery communicates via messages, usually using a broker to mediate between clients and workers.

- 主干：Celery communicates via messages.（Celery 通过消息进行通信）
- 关键结构：**via** = 通过、经由
- usually using a broker —— 通常使用一个 broker
- to mediate between clients and workers —— 在客户端和工作者之间进行协调
- 全句翻译：Celery 通过消息进行通信，通常使用一个 broker 在客户端（client）和工作进程（worker）之间充当中间人。

---

## 三、练习（3 道）

1. 填空：Task ______ are used to distribute work.（提示：队列，复数）
2. 翻译成中文：Celery communicates via messages.
3. 找主旨：这篇 README 主要想告诉你什么？（单选）
   A. Celery 只能在一台电脑上跑、很慢
   B. Celery 是 Python 的分布式任务队列，用 broker 在 client 和 worker 之间传消息
   C. Celery 只能处理数据库

---

## 四、小测验（3 道，答案见文末）

1. "queue" 的中文意思是？
2. "broker" 在任务队列里扮演什么角色？
3. "worker" 是「发任务」还是「执行任务」的一方？

---

## 答案
- 练习：1. queues  2. Celery 通过消息进行通信。  3. B
- 测验：1. 队列  2. 消息代理（在 client 和 worker 之间传话的中间人）  3. 执行任务的一方

> 来源：https://github.com/celery/celery
