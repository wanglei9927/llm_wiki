# 30 分钟读文档 · 读懂 Redis 的 README

> 今天读：Redis —— 一个内存数据结构存储（in-memory data structure store）。
> 素材出处：https://github.com/redis/redis

---

## 一、生词（5 个）

### 1. cache · /kæʃ/ · 名词 / 动词
**释义**：缓存
- 英文例句：Redis is the fastest **cache**; **Caching** supports multiple eviction policies.
- 中文例句：把热数据放到**缓存**里，读取更快。
- 记忆技巧：cache 发音 /kæʃ/（不是「卡彻」），意思是「暂存处」。编程里 cache = 把常用数据临时存起来，避免每次都去查慢的数据库。

### 2. memory · /ˈmeməri/ · 名词
**释义**：内存
- 英文例句：Redis keeps data primarily in **memory**.
- 中文例句：数据存在**内存**里，所以很快。
- 记忆技巧：memory = 内存/记忆。in memory = 在内存里（区别于存在硬盘 disk 上）。内存比硬盘快得多，所以 Redis 极快。

### 3. latency · /ˈleɪtənsi/ · 名词
**释义**：延迟（响应的时间差）
- 英文例句：It achieves extremely low **latency** (often sub-millisecond).
- 中文例句：这个系统的**延迟**不到 1 毫秒。
- 记忆技巧：latent（潜伏的）+ -cy → 潜伏的时间 = 延迟。编程里 latency 指「发出请求到收到响应之间的耗时」，越低越快。

### 4. performance · /pərˈfɔːrməns/ · 名词
**释义**：性能
- 英文例句：**Performance**: ... achieves extremely low latency.
- 中文例句：这台机器的**性能**很好。
- 记忆技巧：perform（表现、执行）+ -ance → 表现 = 性能。编程里 performance = 系统跑得快不快、好不好。

### 5. session · /ˈseʃn/ · 名词
**释义**：会话（一次交互/连接）
- 英文例句：Distributed **Session** Store; **Session** management.
- 中文例句：用户登录后会创建一个**会话**。
- 记忆技巧：session = 会话、一场。编程里 session 指「用户和系统之间一次持续的交互」，session 数据就是这次交互的临时状态。

---

## 二、长难句拆解（2 句）

### 句 1
> Because Redis keeps data primarily in memory and uses efficient data structures, it achieves extremely low latency (often sub-millisecond) for both read and write operations.

- 主干：it achieves extremely low latency.（它实现了极低的延迟）
- 原因状语：Because Redis keeps data primarily in memory and uses efficient data structures —— 因为 Redis 主要把数据保存在内存中，并使用高效的数据结构
- 关键结构：**Because ... , it achieves ...** = 因为……，所以它能做到……
- sub-millisecond = 亚毫秒级（不到 1 毫秒）
- 全句翻译：因为 Redis 主要把数据保存在内存中、并使用高效的数据结构，所以它对读和写操作都能实现极低的延迟（通常是亚毫秒级）。

### 句 2
> Redis is a popular choice for developers worldwide due to its combination of speed, flexibility, and rich feature set.

- 主干：Redis is a popular choice for developers worldwide.（Redis 是全世界开发者的热门选择）
- 关键结构：**due to ...** = 由于……
- its combination of speed, flexibility, and rich feature set —— 它「速度 + 灵活性 + 丰富功能」的组合
- 全句翻译：由于速度、灵活性和丰富功能集三者的结合，Redis 成为全世界开发者的热门选择。

---

## 三、练习（3 道）

1. 填空：Redis keeps data primarily in ______.（提示：内存）
2. 翻译成中文：It achieves extremely low latency.
3. 找主旨：这篇 README 主要想告诉你什么？（单选）
   A. Redis 很慢、只能存硬盘
   B. Redis 是内存数据结构存储，做缓存、会话、队列等，速度极快、延迟极低
   C. Redis 只能存图片

---

## 四、小测验（3 道，答案见文末）

1. "cache" 的中文意思是？
2. "latency" 指什么？越低代表什么？
3. "session" 在编程里指什么？

---

## 答案
- 练习：1. memory  2. 它实现了极低的延迟。  3. B
- 测验：1. 缓存  2. 延迟（请求到响应的时间差），越低越快  3. 会话（用户和系统之间一次持续的交互）

> 来源：https://github.com/redis/redis
