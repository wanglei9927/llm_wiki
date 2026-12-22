# 30 分钟读文档 · 读懂 GitPython 的 README

> 今天读：GitPython —— 用 Python 操作 Git 仓库的库。
> 素材出处：https://github.com/gitpython-developers/GitPython

---

## 一、生词（5 个）

### 1. repository · /rɪˈpɑːzətɔːri/ · 名词
**释义**：仓库（代码库）
- 英文例句：A python library used to interact with git **repositories**.
- 中文例句：把这个项目克隆到你的**仓库**里。
- 记忆技巧：re-（回去）+ pository（存放）→ 存放东西的地方 = 仓库。编程里 repository（常缩写 repo）指「存代码的地方」，git repository = git 代码仓库。

### 2. dependency · /dɪˈpendənsi/ · 名词
**释义**：依赖（项目需要借用的其他包/库）
- 英文例句：The list of **dependencies** are listed in requirements.txt.
- 中文例句：这个库有很多**依赖**，需要先安装。
- 记忆技巧：depend（依赖）+ -ency → 依赖的东西 = 依赖。编程里 dependency = 你的项目「依赖」的第三方库，装它们才能跑。

### 3. abstraction · /æbˈstrækʃn/ · 名词
**释义**：抽象（把复杂细节封装成简单接口）
- 英文例句：It provides **abstractions** of git objects.
- 中文例句：这个库提供了 git 对象的**抽象**。
- 记忆技巧：abstract（抽象的）+ -ion → 抽象。编程里 abstraction = 把底层复杂细节「藏起来」，只给你一个简单的接口用。

### 4. interface · /ˈɪntərfeɪs/ · 名词
**释义**：接口（你调用功能的那一层）
- 英文例句：Exposing GitPython's high-level **interfaces**.
- 中文例句：这个类提供了一个简单的**接口**。
- 记忆技巧：inter（之间）+ face（面）→ 两个东西之间的「面」= 接口。编程里 interface = 你调用功能的那一层「入口」，你不需要知道它内部怎么实现。

### 5. release · /rɪˈliːs/ · 名词 / 动词
**释义**：发布、版本
- 英文例句：How to make a new **release**.
- 中文例句：这个版本已经**发布**了。
- 记忆技巧：release = 放开、发布。编程里 release = 把新版本「发布」出去（v1.0、v2.0 这种正式版本）。

---

## 二、长难句拆解（2 句）

### 句 1
> GitPython is a python library used to interact with git repositories, high-level like git-porcelain, or low-level like git-plumbing.

- 主干：GitPython is a python library.（GitPython 是一个 Python 库）
- 后置修饰：used to interact with git repositories —— 用于与 git 仓库交互
- high-level like git-porcelain —— 高层的，像 git-porcelain（porcelain 指「瓷器」层，即用户友好的高层命令）
- or low-level like git-plumbing —— 或者底层的，像 git-plumbing（plumbing 指「管道」层，即底层命令）
- 全句翻译：GitPython 是一个用于与 git 仓库交互的 Python 库，既可以是高层的（像 git 的「瓷器」命令），也可以是底层的（像 git 的「管道」命令）。

### 句 2
> It provides abstractions of git objects for easy access of repository data, often backed by calling the git command-line program.

- 主干：It provides abstractions of git objects.（它提供了 git 对象的抽象）
- 目的：for easy access of repository data —— 以便方便地访问仓库数据
- 补充：often backed by calling the git command-line program —— 通常是通过调用 git 命令行程序来实现的
- 关键结构：**backed by** = 由……支撑、靠……实现
- 全句翻译：它提供 git 对象的抽象，以便方便地访问仓库数据——这通常是通过调用 git 命令行程序来支撑实现的。

---

## 三、练习（3 道）

1. 填空：GitPython is used to interact with git ______.（提示：仓库，复数）
2. 翻译成中文：It provides abstractions of git objects.
3. 找主旨：这篇 README 主要想告诉你什么？（单选）
   A. GitPython 很慢、不能操作 git
   B. GitPython 是用 Python 操作 git 仓库的库，既支持高层也支持底层操作
   C. GitPython 只能画图

---

## 四、小测验（3 道，答案见文末）

1. "repository"（常缩写 repo）的中文意思是？
2. "dependency" 在编程里指什么？
3. "release" 作名词时指什么？

---

## 答案
- 练习：1. repositories  2. 它提供了 git 对象的抽象。  3. B
- 测验：1. 仓库、代码库  2. 依赖（项目需要借用的第三方库/包）  3. 发布、版本（如 v1.0、v2.0）

> 来源：https://github.com/gitpython-developers/GitPython
