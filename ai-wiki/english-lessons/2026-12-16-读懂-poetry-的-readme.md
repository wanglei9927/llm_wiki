# 30 分钟读文档 · 读懂 Poetry 的 README

> 今天读：Poetry —— 一个让 Python 打包和依赖管理变简单的工具。
> 素材出处：https://github.com/python-poetry/poetry

---

## 一、生词（5 个）

### 1. declare · /dɪˈkler/ · 动词
**释义**：声明（declare dependencies = 声明依赖）
- 英文例句：Poetry helps you **declare**, manage and install dependencies.
- 中文例句：在配置文件里**声明**项目依赖。
- 记忆技巧：de（完全）+ clare（清楚）→ 说清楚 = 声明。编程里 declare 常指「在配置里写清楚要用什么」。

### 2. manage · /ˈmænɪdʒ/ · 动词
**释义**：管理
- 英文例句：Declare, **manage** and install dependencies.
- 中文例句：用这个工具**管理**项目依赖。
- 记忆技巧：manage = 管理、处理。同源词 manager（管理者）、management（管理）。文档里 manage 常指「管理依赖/配置」。

### 3. ensure · /ɪnˈʃʊr/ · 动词
**释义**：确保、保证
- 英文例句：**Ensuring** you have the right stack everywhere.
- 中文例句：**确保**每个环境装的依赖都一样。
- 记忆技巧：en（使）+ sure（确定）→ 使确定 = 确保。和 make sure 同义。文档里 ensure 后面常接「确保某件事成立」。

### 4. replace · /rɪˈpleɪs/ · 动词
**释义**：替换、取代（replace A with B = 用 B 取代 A）
- 英文例句：Poetry **replaces** setup.py and requirements.txt with pyproject.toml.
- 中文例句：用新文件**取代**旧的配置文件。
- 记忆技巧：re（重新）+ place（放）→ 重新放一个 = 替换。文档里 replace X with Y = 用 Y 替换 X。

### 5. version · /ˈvɜːrʒn/ · 名词
**释义**：版本
- 英文例句：**Stable Version**；Python **Versions**.
- 中文例句：这个工具的最新**版本**是多少？
- 记忆技巧：version = 版本。文档/README 里 version 极常见：stable version（稳定版）、pre-release version（预发布版）。

---

## 二、长难句拆解（2 句）

### 句 1
> Poetry helps you declare, manage and install dependencies of Python projects, ensuring you have the right stack everywhere.

- 主干：Poetry helps you declare, manage and install dependencies.（Poetry 帮你声明、管理、安装依赖）
- 后置：of Python projects —— Python 项目的（依赖）
- 关键结构：**ensuring ...** = 分词作状语，表结果，等于 "so that you have ..."
- ensuring you have the right stack everywhere —— 从而确保你在每个环境里都有正确的技术栈
- 全句翻译：Poetry 帮你声明、管理和安装 Python 项目的依赖，从而确保你在每个地方都有正确的技术栈。

### 句 2
> Poetry replaces setup.py, requirements.txt, setup.cfg, MANIFEST.in and Pipfile with a simple pyproject.toml based project format.

- 主干：Poetry replaces ... with a simple project format.（Poetry 用……取代……）
- 关键结构：**replace A, B, C ... with D** = 用 D 取代 A、B、C 这一堆东西
- 被替换的：setup.py、requirements.txt、setup.cfg、MANIFEST.in、Pipfile（都是传统 Python 打包配置文件）
- 替换成：a simple pyproject.toml based project format —— 一个基于 pyproject.toml 的简单项目格式
- 全句翻译：Poetry 用一个基于 pyproject.toml 的简单项目格式，取代了 setup.py、requirements.txt、setup.cfg、MANIFEST.in 和 Pipfile。

---

## 三、练习（3 道）

1. 填空：Poetry helps you ______, manage and install dependencies.（提示：声明）
2. 翻译成中文：Ensuring you have the right stack everywhere.
3. 找主旨：这篇 README 主要想告诉你什么？（单选）
   A. Poetry 很慢、只能装包
   B. Poetry 是个 Python 依赖管理/打包工具，用 pyproject.toml 取代一堆旧配置文件
   C. Poetry 只能写前端

---

## 四、小测验（3 道，答案见文末）

1. "replace A with B" 是什么意思？
2. "ensure" 的意思是？
3. "version" 的中文意思是？

---

## 答案
- 练习：1. declare  2. 确保你在每个环境里都有正确的技术栈。  3. B
- 测验：1. 用 B 替换/取代 A  2. 确保、保证  3. 版本

> 来源：https://github.com/python-poetry/poetry
