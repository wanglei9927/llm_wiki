# 30 分钟读文档 · 读懂 Playwright 的 README

> 今天读：Playwright —— 一个用 Python 自动化浏览器的库。
> 素材出处：https://github.com/microsoft/playwright-python

---

## 一、生词（5 个）

### 1. browser · /ˈbraʊzər/ · 名词
**释义**：浏览器
- 英文例句：Automate Chromium, Firefox and WebKit **browsers**.
- 中文例句：用代码操控**浏览器**。
- 记忆技巧：browse（浏览）+ -er（…的东西）→ 用来「浏览」网页的东西 = 浏览器。Chrome/Firefox/Safari 都是 browser。

### 2. automate · /ˈɔːtəmeɪt/ · 动词
**释义**：自动化（让机器代替人做）
- 英文例句：A library to **automate** browsers with a single API.
- 中文例句：把重复操作**自动化**。
- 记忆技巧：auto（自动）+ mate（使…）→ 使自动 = 自动化。automate = 写代码让电脑替你重复执行；automation（名词）自动化。

### 3. launch · /lɔːntʃ/ · 动词
**释义**：启动、发射
- 英文例句：`browser = browser_type.**launch**()`.
- 中文例句：**启动**浏览器。
- 记忆技巧：launch = 发射/启动。编程里 launch = 把程序/浏览器「启动」起来（如 launch a browser 启动浏览器）。

### 4. screenshot · /ˈskriːnʃɑːt/ · 名词 / 动词
**释义**：截图
- 英文例句：`page.**screenshot**(path='example.png')`.
- 中文例句：给页面截个**图**。
- 记忆技巧：screen（屏幕）+ shot（拍摄）→ 给屏幕「拍一张」= 截图。编程里 screenshot = 把当前页面画面保存成图片。

### 5. reliable · /rɪˈlaɪəbl/ · 形容词
**释义**：可靠的
- 英文例句：Automation that is ever-green, capable, **reliable** and fast.
- 中文例句：这个工具很**可靠**。
- 记忆技巧：rely（依赖）+ -able（能…的）→ 能依赖的 = 可靠的。reliable = 靠得住、不会时不时出问题。

---

## 二、长难句拆解（2 句）

### 句 1
> Playwright is a Python library to automate Chromium, Firefox and WebKit browsers with a single API.

- 主干：Playwright is a Python library.（Playwright 是一个 Python 库）
- 目的：to automate ... browsers —— 用于自动化……浏览器
- 三个浏览器：Chromium、Firefox、WebKit
- 关键结构：**with a single API** = 用同一个 API
- 全句翻译：Playwright 是一个 Python 库，用同一个 API 就能自动化操作 Chromium、Firefox 和 WebKit 浏览器。

### 句 2
> Playwright delivers automation that is ever-green, capable, reliable and fast.

- 主干：Playwright delivers automation.（Playwright 提供自动化能力）
- 定语从句：that is ever-green, capable, reliable and fast —— 这种自动化是「常青、能干、可靠、快速」的
- 四个并列形容词：ever-green（常青）、capable（能干）、reliable（可靠）、fast（快速）
- 全句翻译：Playwright 提供的自动化能力常青、强大、可靠、快速。

---

## 三、练习（3 道）

1. 填空：A Python library to ______ browsers.（提示：自动化）
2. 翻译成中文：Playwright is a Python library to automate browsers with a single API.
3. 找主旨：这篇 README 主要想告诉你什么？（单选）
   A. Playwright 很慢、只能手动操作
   B. Playwright 用 Python 自动化操作 Chromium/Firefox/WebKit 浏览器，一套 API 通吃，可靠且快
   C. Playwright 只能截图

---

## 四、小测验（3 道，答案见文末）

1. "browser" 的中文意思是？
2. "launch" 在编程里指什么？
3. "screenshot" 是什么？

---

## 答案
- 练习：1. automate  2. Playwright 是一个用同一套 API 自动化操作浏览器的 Python 库。  3. B
- 测验：1. 浏览器  2. 启动（把程序/浏览器跑起来）  3. 截图（把页面画面存成图片）

> 来源：https://github.com/microsoft/playwright-python
