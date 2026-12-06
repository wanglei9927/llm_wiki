# 30 分钟读文档 · 读懂 Typer 的 README

> 今天读：Typer —— 一个用 Python 类型提示构建命令行（CLI）工具的库。
> 素材出处：https://github.com/fastapi/typer

---

## 一、生词（5 个）

### 1. command · /kəˈmænd/ · 名词 / 动词
**释义**：命令
- 英文例句：It's also a **command** line tool to run scripts.
- 中文例句：在终端里输入这条**命令**。
- 记忆技巧：command 就是「命令」。CLI = Command Line Interface（命令行界面）。command line tool = 命令行工具。

### 2. argument · /ˈɑːrɡjumənt/ · 名词
**释义**：参数、实参（传给命令/函数的值）
- 英文例句：Missing **argument** 'name'.
- 中文例句：这条命令少了一个**参数**。
- 记忆技巧：argument 日常是「争论」，编程里是「参数」——把值「递给」程序。别和 parameter（形参）混：argument 是实际传进去的值。

### 3. option · /ˈɑːpʃn/ · 名词
**释义**：选项
- 英文例句：Grow in complexity... with **options** and arguments.
- 中文例句：这条命令有三个**选项**。
- 记忆技巧：option = 可选的「选项」。命令行里 `--help`、`--name` 这种就是 options。同源词 optional（可选的，之前学过）。

### 4. automatically · /ˌɔːtəˈmætɪkli/ · 副词
**释义**：自动地
- 英文例句：**Automatically** converting them to CLI applications.
- 中文例句：这个工具会**自动**转换。
- 记忆技巧：automatic（自动的）+ -ally（副词后缀）→ 自动地。文档里几乎必见，形容「不用你动手」。

### 5. convert · /kənˈvɜːrt/ · 动词
**释义**：转换
- 英文例句：Automatically **converting** them to CLI applications.
- 中文例句：把这个脚本**转换**成一个命令行工具。
- 记忆技巧：con（一起）+ vert（转）→ 转过来 = 转换。同源词 convert 的名词 conversion（转换）。

---

## 二、长难句拆解（2 句）

### 句 1
> Typer is a library for building CLI applications that users will love using and developers will love creating.

- 主干：Typer is a library.（Typer 是一个库）
- for building CLI applications —— 用来构建 CLI 应用
- that 从句：that users will love using and developers will love creating —— 用户爱用、开发者爱造的（that 引导定语从句修饰 applications）
- 全句翻译：Typer 是一个用来构建 CLI 应用的库——用户会爱用、开发者会爱造。

### 句 2
> It's also a command line tool to run scripts, automatically converting them to CLI applications.

- 主干：It's also a command line tool.（它也是一个命令行工具）
- to run scripts —— 用来运行脚本
- 后半句：automatically converting them to CLI applications —— 现在分词短语（converting）表伴随，相当于「自动把它们转换成 CLI 应用」
- 全句翻译：它也是一个用来运行脚本的命令行工具，能自动把脚本转换成 CLI 应用。

---

## 三、练习（3 道）

1. 填空：Missing ______ 'name'.（提示：参数）
2. 翻译成中文：It's also a command line tool to run scripts.
3. 找主旨：这篇 README 主要想告诉你什么？（单选）
   A. Typer 只能做网页
   B. Typer 是个用类型提示构建 CLI 工具的库，介绍它的特点、怎么装、怎么用
   C. Typer 只能运行 Python 脚本

---

## 四、小测验（3 道，答案见文末）

1. "command" 的中文意思是？
2. "argument" 和 "option" 在命令行里分别是什么？
3. "automatically" 的词根是什么？

---

## 答案
- 练习：1. argument  2. 它也是一个用来运行脚本的命令行工具。  3. B
- 测验：1. 命令  2. 参数（传值）/ 选项（开关，如 --help）  3. automatic（自动的）

> 来源：https://github.com/fastapi/typer
