# 30 分钟读文档 · 读懂 ruff 的 README

> 今天读：ruff —— 一个极快的 Python 代码检查器（linter）和格式化工具。
> 素材出处：https://github.com/astral-sh/ruff

---

## 一、生词（5 个）

### 1. linter · /ˈlɪntər/ · 名词
**释义**：代码检查器（帮你找出代码里毛病/不规范的工具）
- 英文例句：ruff is an extremely fast Python **linter** and code formatter.
- 中文例句：这个 **linter** 能自动找出我代码里的问题。
- 记忆技巧：lint（绒毛、瑕疵）+ -er（…的工具）→ 挑出代码里「小瑕疵」的工具 = 代码检查器。

### 2. formatter · /ˈfɔːrmætər/ · 名词
**释义**：格式化工具（把代码排版整齐）
- 英文例句：ruff is a Python linter and code **formatter**.
- 中文例句：这个 **formatter** 把代码排版得整整齐齐。
- 记忆技巧：format（格式）+ -er（…的工具）→ 统一「格式」的工具 = 格式化工具。

### 3. rule · /ruːl/ · 名词
**释义**：规则
- 英文例句：Over 900 built-in **rules**.
- 中文例句：这个 linter 内置了 900 条**规则**。
- 记忆技巧：rule 就是「规矩、规则」。文档里 "rules" 常指「检查规则」（一条规则 = 一种要被查的问题）。

### 4. fix · /fɪks/ · 动词 / 名词
**释义**：修复；修复方案
- 英文例句：**Fix** support, for automatic error correction.
- 中文例句：请**修复**这个 bug。
- 记忆技巧：fix 短小好记 = 修理、修好。文档里 "fix" 常指「自动修复」功能（一条命令帮你改好代码）。

### 5. configuration · /kənˌfɪɡjəˈreɪʃn/ · 名词
**释义**：配置
- 英文例句：hierarchical and cascading **configuration**.
- 中文例句：这是这个工具的**配置**文件。
- 记忆技巧：configure（配置）+ -ation（名词后缀）→ 配置。文档里常见缩写 config。

---

## 二、长难句拆解（2 句）

### 句 1
> Ruff aims to be orders of magnitude faster than alternative tools while integrating more functionality behind a single, common interface.

- 主干：Ruff aims to be faster.（Ruff 的目标是更快）
- 关键结构：**aim to do sth** = 旨在做某事、目标是做某事
- 重点短语：**orders of magnitude** = 数量级（快好几个「数量级」= 快几十倍、几百倍）
- 后半句：while integrating more functionality... —— while + 现在分词 = 同时整合更多功能
- 全句翻译：Ruff 的目标是比其它工具快好几个数量级，同时把更多功能整合到一个统一的接口里。

### 句 2
> Fix support, for automatic error correction (e.g., automatically remove unused imports).

- 主干：Fix support —— 修复支持（这是一个名词短语，列表里的一个条目）
- for automatic error correction —— 用于自动纠错
- 括号里：e.g., automatically remove unused imports —— **e.g.** = 例如（拉丁语 exempli gratia）；unused imports = 未使用的导入
- 全句翻译：（提供）修复支持，用于自动纠错（例如自动删除未使用的导入）。

---

## 三、练习（3 道）

1. 填空：Over 900 built-in ______.（提示：规则）
2. 翻译成中文：Fix support, for automatic error correction.
3. 找主旨：这篇 README 主要想告诉你什么？（单选）
   A. ruff 很慢、功能很少
   B. ruff 是个极快的 Python linter + 格式化工具，介绍它的特点、怎么装、能干啥
   C. ruff 只能格式化 JSON

---

## 四、小测验（3 道，答案见文末）

1. "linter" 的中文意思是？
2. "e.g." 在英文里表示什么意思？
3. "aim to do sth" 是什么意思？

---

## 答案
- 练习：1. rules  2. 修复支持，用于自动纠错。  3. B
- 测验：1. 代码检查器  2. 例如  3. 旨在做某事、目标是做某事

> 来源：https://github.com/astral-sh/ruff
