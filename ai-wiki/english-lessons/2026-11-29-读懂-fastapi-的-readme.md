# 30 分钟读文档 · 读懂 FastAPI 的 README

> 今天读：FastAPI —— 一个现代、高性能的 Python Web 框架。
> 素材出处：https://github.com/fastapi/fastapi

---

## 一、生词（5 个）

### 1. framework · /ˈfreɪmwɜːrk/ · 名词
**释义**：框架（写程序用的骨架/脚手架）
- 英文例句：FastAPI is a modern, fast, web **framework** for building APIs.
- 中文例句：这个 Web **框架** 很好上手。
- 记忆技巧：frame（框、骨架）+ work（作品）→ 给你一个「骨架」让你往里填代码，就是框架。

### 2. performance · /pərˈfɔːrməns/ · 名词
**释义**：性能；表现
- 英文例句：Very high **performance**, on par with NodeJS and Go.
- 中文例句：这台机器的**性能**很好。
- 记忆技巧：perform（执行、表演）+ -ance（名词后缀）→ 执行得好不好 = 性能/表现。文档里几乎总指「跑得快不快」。

### 3. feature · /ˈfiːtʃər/ · 名词
**释义**：特性、功能
- 英文例句：The key **features** are: Fast, Fast to code, Fewer bugs...
- 中文例句：这个新版本加了几个新**功能**。
- 记忆技巧：feature = 一个产品「特别有的功能」。和 future（未来）只差一个字母，别混：feature 是「功能」，future 是「未来」。

### 4. deploy · /dɪˈplɔɪ/ · 动词
**释义**：部署（把程序发布上线、跑起来）
- 英文例句：You can optionally **deploy** your FastAPI app to FastAPI Cloud.
- 中文例句：我们把新版本**部署**到了服务器上。
- 记忆技巧：de-（向下）+ ploy（展开）→ 把代码「铺到」服务器上让它跑起来 = 部署。

### 5. parameter · /pəˈræmɪtər/ · 名词
**释义**：参数
- 英文例句：The path has a path **parameter** item_id that should be an int.
- 中文例句：这个函数有两个**参数**。
- 记忆技巧：para-（旁边、辅助）+ meter（计量）→ 辅助你「控制」某个动作的量 = 参数。文档里常见缩写 param。

---

## 二、长难句拆解（2 句）

### 句 1
> FastAPI is a modern, fast (high-performance), web framework for building APIs with Python based on standard Python type hints.

- 主干：FastAPI is a ... web framework.（FastAPI 是一个 Web 框架）
- 形容词连用：modern, fast (high-performance) —— 现代、快（高性能）
- 后置说明：for building APIs with Python —— 用来「用 Python 构建 API」的框架
- 最后一块：based on standard Python type hints —— 基于 Python 标准类型提示（based on = 基于）
- 全句翻译：FastAPI 是一个现代、高性能的 Web 框架，用 Python 构建 API，基于标准的 Python 类型提示。

### 句 2
> As the q parameter is declared with = None, it is optional.

- 前半句：As the q parameter is declared with = None —— As = 因为 / 由于，declared = 被声明为
- 主干：it is optional.（它是可选的）
- 全句翻译：因为 q 参数被声明为 = None，所以它是可选的。
- 要点：文档里 "As ..." 开头常表「因为/既然」，不是「当……时」。

---

## 三、练习（3 道）

1. 填空：FastAPI is a modern, fast, web _______ for building APIs.（提示：框架）
2. 翻译成中文：The key features are: Fast, Fast to code, Fewer bugs.
3. 找主旨：这篇 README 主要想告诉你什么？（单选）
   A. FastAPI 很慢、很难用
   B. FastAPI 是个高性能、易学的 Web 框架，介绍它的特点、怎么装、怎么跑
   C. FastAPI 只能做命令行工具

---

## 四、小测验（3 道，答案见文末）

1. "framework" 的中文意思是？
2. "deploy" 是动词还是名词？中文意思是？
3. "As the q parameter is declared with = None, it is optional." 这句话里的 "As" 表示什么意思？

---

## 答案
- 练习：1. framework  2. 关键特性是：快、写代码快、更少的 bug。  3. B
- 测验：1. 框架  2. 动词，部署  3. 因为 / 既然

> 来源：https://github.com/fastapi/fastapi
