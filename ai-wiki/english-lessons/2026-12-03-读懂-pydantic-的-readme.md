# 30 分钟读文档 · 读懂 Pydantic 的 README

> 今天读：Pydantic —— 一个用 Python 类型提示做数据校验的库。
> 素材出处：https://github.com/pydantic/pydantic

---

## 一、生词（5 个）

### 1. validation · /ˌvælɪˈdeɪʃn/ · 名词
**释义**：校验、验证（检查数据对不对）
- 英文例句：Data **validation** using Python type hints.
- 中文例句：这个库能做数据**校验**。
- 记忆技巧：valid（有效的）+ -ation（名词后缀）→ 检查「是否有效」= 校验。文档里常见动词形式 validate（校验）。

### 2. define · /dɪˈfaɪn/ · 动词
**释义**：定义、规定
- 英文例句：**Define** how data should be in pure, canonical Python.
- 中文例句：先**定义**数据结构，再校验。
- 记忆技巧：de（加强）+ fine（界限）→ 划清「界限」= 定义。文档里 define 就是「规定好某样东西长什么样」。

### 3. rewrite · /ˌriːˈraɪt/ · 动词 / 名词
**释义**：重写
- 英文例句：Pydantic V2 is a ground-up **rewrite**.
- 中文例句：这个版本是对旧版的一次彻底**重写**。
- 记忆技巧：re（重新）+ write（写）→ 重新写 = 重写。ground-up rewrite = 从头/彻底重写。

### 4. pure · /pjʊr/ · 形容词
**释义**：纯粹的、纯净的
- 英文例句：Define how data should be in **pure**, canonical Python.
- 中文例句：这是**纯** Python 写的。
- 记忆技巧：pure 就是「纯」。文档里 "pure Python" = 纯 Python（不依赖其它语言）。

### 5. extensible · /ɪkˈstensəbl/ · 形容词
**释义**：可扩展的
- 英文例句：Fast and **extensible**, Pydantic plays nicely with your linters.
- 中文例句：这个框架设计得很**可扩展**。
- 记忆技巧：extend（扩展）+ -ible（可…的）→ 可扩展的。同源词 extension（扩展、扩展名）。

---

## 二、长难句拆解（2 句）

### 句 1
> Define how data should be in pure, canonical Python; validate it with Pydantic.

- 前半句：Define how data should be —— 定义「数据应该是什么样」
- 关键结构：**how data should be** = 数据应该怎么样（how 引导的名词性从句，做 define 的宾语）
- in pure, canonical Python —— 用纯粹的、规范的 Python
- 后半句：; validate it with Pydantic —— 分号连接，用 Pydantic 校验它
- 全句翻译：用纯粹的、规范的 Python 定义数据应该是什么样；再用 Pydantic 去校验它。

### 句 2
> Pydantic V2 is a ground-up rewrite that offers many new features, performance improvements, and some breaking changes.

- 主干：Pydantic V2 is a rewrite.（Pydantic V2 是一次重写）
- 修饰：ground-up —— 从地基起的 = 彻底的
- that 从句：that offers many new features... —— 提供了许多新特性、性能提升、以及一些破坏性变更
- 重点短语：**breaking changes** = 破坏性变更（新版本里「会破坏旧代码」的改动，文档升级时特别要看这个）
- 全句翻译：Pydantic V2 是一次彻底的重写，提供了许多新特性、性能提升，以及一些破坏性变更。

---

## 三、练习（3 道）

1. 填空：Data ______ using Python type hints.（提示：校验）
2. 翻译成中文：Fast and extensible, Pydantic plays nicely with your linters.
3. 找主旨：这篇 README 主要想告诉你什么？（单选）
   A. Pydantic 只能做界面
   B. Pydantic 是个用 Python 类型提示做数据校验的库，介绍它的特点、怎么装、怎么用
   C. Pydantic 只能校验 JSON

---

## 四、小测验（3 道，答案见文末）

1. "validation" 的中文意思是？
2. "rewrite" 的构词是？（前缀 + 词根）
3. "breaking changes" 是什么意思？

---

## 答案
- 练习：1. validation  2. 又快又可扩展，Pydantic 能和你的 linter 友好协作。  3. B
- 测验：1. 校验、验证  2. re（重新）+ write（写）  3. 破坏性变更（会破坏旧代码的改动）

> 来源：https://github.com/pydantic/pydantic
