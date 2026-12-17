# 30 分钟读文档 · 读懂 SQLAlchemy 的 README

> 今天读：SQLAlchemy —— Python 的 SQL 工具包和 ORM（对象关系映射器）。
> 素材出处：https://github.com/sqlalchemy/sqlalchemy

---

## 一、生词（5 个）

### 1. database · /ˈdeɪtəbeɪs/ · 名词
**释义**：数据库
- 英文例句：Efficient and high-performing **database** access.
- 中文例句：把数据存进**数据库**。
- 记忆技巧：data（数据）+ base（基地）→ 存数据的「基地」= 数据库。编程里 database 是最核心的概念之一，缩写 DB。

### 2. query · /ˈkwɪri/ · 名词 / 动词
**释义**：查询（query 数据 = 查询数据）
- 英文例句：A relationally-oriented **query** system；writing **queries**.
- 中文例句：写一条 SQL **查询**。
- 记忆技巧：query = 查询、提问。数据库里 query 是「从库里取符合条件的数据」。SQL 全称就是 Structured Query Language（结构化查询语言）。

### 3. transaction · /trænˈzækʃn/ · 名词
**释义**：事务（数据库里一组「要么全成功、要么全失败」的操作）
- 英文例句：**Transactions** should be the norm.
- 中文例句：这笔操作要放进一个**事务**里。
- 记忆技巧：trans（转移）+ action（动作）→ 一整套「动作」= 事务。数据库里 transaction 保证一组操作要么都成功、要么都回滚。

### 4. commit · /kəˈmɪt/ · 动词
**释义**：提交（把事务里的改动真正写入数据库）
- 英文例句：Nothing goes to permanent storage until **commit()** is called.
- 中文例句：调用 **commit** 把改动真正写进去。
- 记忆技巧：commit = 提交、承诺。数据库里 commit() 之前，改动都还没「落盘」；commit() 之后才算真正保存。

### 5. schema · /ˈskiːmə/ · 名词
**释义**：结构、模式（数据库的「表结构」）
- 英文例句：**Schema** metadata；relational **schema**.
- 中文例句：这个数据库的**结构**要重新设计。
- 记忆技巧：schema = 模式、蓝图。数据库里 schema 指「有哪些表、每张表有什么字段、表之间什么关系」这一整套结构。

---

## 二、长难句拆解（2 句）

### 句 1
> SQLAlchemy is the Python SQL toolkit and Object Relational Mapper that gives application developers the full power and flexibility of SQL.

- 主干：SQLAlchemy is the Python SQL toolkit and Object Relational Mapper.（SQLAlchemy 是 Python 的 SQL 工具包和对象关系映射器）
- that 从句：that gives application developers the full power and flexibility of SQL —— 它把 SQL 的全部能力和灵活性交给应用开发者
- 关键结构：**give sb sth** = 给某人某物（give developers the power）
- 全句翻译：SQLAlchemy 是 Python 的 SQL 工具包和对象关系映射器，它把 SQL 的全部能力和灵活性交给了应用开发者。

### 句 2
> With SQLAlchemy's ORM, nothing goes to permanent storage until commit() is called.

- 主干：nothing goes to permanent storage（没有任何东西会被写入永久存储）
- 关键结构：**not ... until ...** = 直到……才……
- until commit() is called —— 直到调用了 commit()（为止）
- 全句翻译：使用 SQLAlchemy 的 ORM 时，直到你调用 commit()，才有数据被真正写入永久存储。

---

## 三、练习（3 道）

1. 填空：Writing SQL ______.（提示：查询，复数）
2. 翻译成中文：Nothing goes to permanent storage until commit() is called.
3. 找主旨：这篇 README 主要想告诉你什么？（单选）
   A. SQLAlchemy 很慢、只能存文本
   B. SQLAlchemy 是 Python 的 SQL 工具包和 ORM，让你既能用对象、又能完全掌控 SQL
   C. SQLAlchemy 只能连 MySQL

---

## 四、小测验（3 道，答案见文末）

1. "query" 的中文意思是？
2. "transaction" 在数据库里指什么？
3. "commit" 在数据库里是做什么的？

---

## 答案
- 练习：1. queries  2. 直到调用 commit()，才有数据被真正写入永久存储。  3. B
- 测验：1. 查询  2. 事务（一组要么全成功、要么全失败的操作）  3. 提交（把改动真正写入数据库）

> 来源：https://github.com/sqlalchemy/sqlalchemy
