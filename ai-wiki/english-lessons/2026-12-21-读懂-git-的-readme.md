# 30 分钟读文档 · 读懂 Git 的 README

> 今天读：Git —— 快速、可扩展的分布式版本控制系统。
> 素材出处：https://github.com/git/git

---

## 一、生词（5 个）

### 1. revision · /rɪˈvɪʒn/ · 名词
**释义**：修订、版本
- 英文例句：A distributed **revision** control system.
- 中文例句：每次提交都是一次**修订**。
- 记忆技巧：re-（再次）+ vision（看）→ 再看一遍（修改）= 修订。version control / revision control = 版本控制，记录文件的每次改动。

### 2. scalable · /ˈskeɪləbl/ · 形容词
**释义**：可扩展的（能随规模变大而不崩）
- 英文例句：Fast, **scalable**, distributed revision control system.
- 中文例句：这个系统是**可扩展**的，能扛住大规模。
- 记忆技巧：scale（规模）+ -able（能…的）→ 能随规模扩张的 = 可扩展的。scalable = 人多了、数据大了，系统照样跑得动。

### 3. command · /kəˈmænd/ · 名词 / 动词
**释义**：命令
- 英文例句：An unusually rich **command** set.
- 中文例句：输入一条**命令**。
- 记忆技巧：command = 命令。编程里 command = 你敲给电脑执行的一条指令（如 `git commit`）。command line 命令行。

### 4. tracker · /ˈtrækər/ · 名词
**释义**：追踪器
- 英文例句：The "stupid content **tracker**".
- 中文例句：Git 是一个内容**追踪器**。
- 记忆技巧：track（追踪）+ -er（…的东西）→ 追踪器。Git 追踪文件内容的每一次变化，所以叫 content tracker。

### 5. maintain · /meɪnˈteɪn/ · 动词
**释义**：维护、保持
- 英文例句：The **maintainer** frequently sends reports.
- 中文例句：有人负责**维护**这个项目。
- 记忆技巧：main（手）+ tain（拿住）→ 用手拿住不放 = 维护、保持。maintain = 持续维护；maintainer（维护者）就是负责维护项目的人。

---

## 二、长难句拆解（2 句）

### 句 1
> Git is a fast, scalable, distributed revision control system with an unusually rich command set that provides both high-level operations and full access to internals.

- 主干：Git is a ... revision control system.（Git 是一个……版本控制系统）
- 三个并列形容词：fast（快速）、scalable（可扩展）、distributed（分布式）——修饰 system
- with an unusually rich command set —— 拥有异常丰富的命令集
- that provides both ... and ... —— 它既提供……又提供……
- high-level operations（高层操作）+ full access to internals（对内部结构的完全访问）
- 全句翻译：Git 是一个快速、可扩展、分布式的版本控制系统，拥有异常丰富的命令集，既提供高层操作，又能完全访问内部结构。

### 句 2
> It was originally written by Linus Torvalds with help of a group of hackers around the net.

- 主干：It was originally written by Linus Torvalds.（它最初是由 Linus Torvalds 写的）
- 关键结构：**was written by** = 由……所写（被动语态）
- with help of a group of hackers —— 在一群黑客的帮助下
- around the net —— 网络上的（来自全网）
- 全句翻译：它最初由 Linus Torvalds 在网络上的一群黑客帮助下编写而成。

---

## 三、练习（3 道）

1. 填空：Git is a distributed ______ control system.（提示：版本、修订）
2. 翻译成中文：Git is a fast, scalable, distributed revision control system.
3. 找主旨：这篇 README 主要想告诉你什么？（单选）
   A. Git 很慢、只能本地用
   B. Git 是快速、可扩展的分布式版本控制系统，由 Linus Torvalds 编写
   C. Git 只能追踪图片

---

## 四、小测验（3 道，答案见文末）

1. "revision" 在版本控制语境里的意思是？
2. "scalable" 的中文意思是？
3. "maintainer" 指什么人？

---

## 答案
- 练习：1. revision  2. Git 是一个快速、可扩展、分布式的版本控制系统。  3. B
- 测验：1. 修订、版本  2. 可扩展的  3. 维护者（负责维护项目的人）

> 来源：https://github.com/git/git
