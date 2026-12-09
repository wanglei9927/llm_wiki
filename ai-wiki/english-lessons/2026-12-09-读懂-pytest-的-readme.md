# 30 分钟读文档 · 读懂 pytest 的 README

> 今天读：pytest —— 一个让写测试变得简单的 Python 测试框架。
> 素材出处：https://github.com/pytest-dev/pytest

---

## 一、生词（5 个）

### 1. test · /test/ · 名词 / 动词
**释义**：测试
- 英文例句：The pytest framework makes it easy to write small **tests**.
- 中文例句：先写一个**测试**验证这段代码。
- 记忆技巧：test = 测试。编程里 test 是「验证代码对不对」的小程序。test framework = 测试框架。

### 2. assert · /əˈsɜːrt/ · 动词
**释义**：断言（编程里「断定某条件为真，否则报错」）
- 英文例句：You can simply use plain **assert** statements.
- 中文例句：用 **assert** 检查结果是否等于 5。
- 记忆技巧：assert = 断定、断言。代码里 `assert inc(3) == 5` 就是「我断言 inc(3) 等于 5，不是就报错」。

### 3. failure · /ˈfeɪljər/ · 名词
**释义**：失败
- 英文例句：FAILURES（失败清单）；1 **failed** in 0.04 seconds.
- 中文例句：这次测试有 3 个**失败**。
- 记忆技巧：fail（失败）+ -ure（名词后缀）→ 失败。测试报告里 FAILURES 那一栏，列的就是没通过的测试。

### 4. scale · /skeɪl/ · 动词
**释义**：扩展、伸缩（scale to = 扩展到）
- 英文例句：Yet **scales** to support complex functional testing.
- 中文例句：这个框架能**扩展**到大型项目。
- 记忆技巧：scale 原义「刻度、规模」→ 动词「改变规模」= 扩展。文档里 scale to 常指「能从小到大扩展」。

### 5. complex · /kəmˈpleks/ · 形容词
**释义**：复杂的
- 英文例句：Support **complex** functional testing.
- 中文例句：这个系统很**复杂**。
- 记忆技巧：complex = 复杂的。反义词 simple（简单的）。文档里 complex 常修饰「复杂的功能/场景」。

---

## 二、长难句拆解（2 句）

### 句 1
> The pytest framework makes it easy to write small tests, yet scales to support complex functional testing for applications and libraries.

- 前半句：The pytest framework makes it easy to write small tests.（pytest 框架让写小测试变得容易）
- 关键结构：**make it easy to do sth**（让做某事容易，之前 Black 课也见过）+ **yet**（然而、但是，表转折）
- 后半句：scales to support complex functional testing —— 又能扩展到支持复杂的功能测试
- 全句翻译：pytest 框架让写小测试变得容易，却又（能）扩展到支持应用和库的复杂功能测试。

### 句 2
> Thanks to pytest's detailed assertion introspection, you can simply use plain assert statements.

- 前半句：Thanks to pytest's detailed assertion introspection —— 多亏了 pytest 详细的断言自省（introspection = 内省、自动分析）
- 关键结构：**thanks to** = 多亏、因为（表原因，褒义）
- 后半句：you can simply use plain assert statements —— 你就能简单地使用普通的 assert 语句
- 全句翻译：多亏了 pytest 详细的断言自省（能力），你就能简单地使用普通的 assert 语句（而不用记一堆 self.assert* 方法名）。

---

## 三、练习（3 道）

1. 填空：The pytest framework makes it easy to write small ______.（提示：测试）
2. 翻译成中文：You can simply use plain assert statements.
3. 找主旨：这篇 README 主要想告诉你什么？（单选）
   A. pytest 很慢、只能测小项目
   B. pytest 是个写测试简单、又能扩展到复杂测试的框架，介绍它的特点、怎么用
   C. pytest 只能测 Python 2

---

## 四、小测验（3 道，答案见文末）

1. "assert" 在编程里的意思是？
2. "thanks to" 是什么意思？
3. "scale" 作动词是什么意思？

---

## 答案
- 练习：1. tests  2. 你可以简单地使用普通的 assert 语句。  3. B
- 测验：1. 断言（断定某条件为真，否则报错）  2. 多亏、因为  3. 扩展、伸缩

> 来源：https://github.com/pytest-dev/pytest
