# 30 分钟读文档 · 读懂 mypy 的 README

> 今天读：mypy —— 一个 Python 的静态类型检查器（不用跑代码就能找 bug）。
> 素材出处：https://github.com/python/mypy

---

## 一、生词（5 个）

### 1. static · /ˈstætɪk/ · 形容词
**释义**：静态的（不运行程序、只看代码来检查）
- 英文例句：Mypy is a **static** type checker for Python.
- 中文例句：这是一个**静态**检查器。
- 记忆技巧：static = 静止的、不动的。static checker（静态检查器）= 不跑代码、光看代码就能查错。反义词 dynamic（动态的）。

### 2. dynamic · /daɪˈnæmɪk/ · 形容词
**释义**：动态的
- 英文例句：Python is a **dynamic** language.
- 中文例句：Python 是一门**动态**语言。
- 记忆技巧：dynam（力量）+ -ic（…的）→ 充满力量、会「动」的 = 动态的。dynamic language = 动态语言（运行时才检查类型）。

### 3. variable · /ˈveriəbl/ · 名词
**释义**：变量
- 英文例句：You're using **variables** and functions correctly.
- 中文例句：给这个**变量**赋个值。
- 记忆技巧：vary（变化）+ -able（可…的）→ 会变的量 = 变量。编程里 variable 就是能存值、值会变的东西。

### 4. function · /ˈfʌŋkʃn/ · 名词
**释义**：函数
- 英文例句：Variables and **functions** in your code.
- 中文例句：这个**函数**返回一个数字。
- 记忆技巧：function = 函数。编程里 function 是「接收输入、做点事、返回输出」的代码块。和 variable 一起，是代码的两大基本要素。

### 5. error · /ˈerər/ · 名词
**释义**：错误
- 英文例句：You'll only see **errors** in your code when you run it.
- 中文例句：这段代码有个**错误**。
- 记忆技巧：error = 错误。文档里 error 常指「程序报的错」。同源词 bug（缺陷/漏洞）。

---

## 二、长难句拆解（2 句）

### 句 1
> Type checkers help ensure that you're using variables and functions in your code correctly.

- 主干：Type checkers help ensure that...（类型检查器帮你确保……）
- 关键结构：**help do sth / help (to) do sth** = 帮助做某事（help 后可直接跟动词原形）
- that 从句：you're using variables and functions correctly —— 你在正确地使用变量和函数
- 全句翻译：类型检查器帮你确保（你）在代码里正确地使用变量和函数。

### 句 2
> Python is a dynamic language, so usually you'll only see errors in your code when you attempt to run it.

- 前半句：Python is a dynamic language.（Python 是一门动态语言）
- 连接：so（所以）—— 引出结果
- 后半句：you'll only see errors ... when you attempt to run it —— 只有当你尝试运行代码时，你才会看到错误
- 关键结构：**when + 从句** = 当……时；attempt to do sth = 尝试做某事
- 全句翻译：Python 是一门动态语言，所以通常只有当你尝试运行代码时，你才会看到错误。

---

## 三、练习（3 道）

1. 填空：Mypy is a ______ type checker for Python.（提示：静态的）
2. 翻译成中文：Type checkers help ensure that you're using variables and functions correctly.
3. 找主旨：这篇 README 主要想告诉你什么？（单选）
   A. mypy 很慢、只能查语法
   B. mypy 是个静态类型检查器，不跑代码就能找 bug，介绍它的特点、怎么用
   C. mypy 只能检查 JavaScript

---

## 四、小测验（3 道，答案见文末）

1. "static" 和 "dynamic" 分别是什么意思？
2. "variable" 的中文意思是？
3. "error" 和 "bug" 都指代码问题，有什么区别？

---

## 答案
- 练习：1. static  2. 类型检查器帮你确保在代码里正确地使用变量和函数。  3. B
- 测验：1. 静态的 / 动态的  2. 变量  3. error 是运行报的错，bug 是代码里的缺陷（都可泛指问题）

> 来源：https://github.com/python/mypy
