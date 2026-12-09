# Python 课程取舍 & Agent 框架路线

> 2026-12-09｜针对「黑马 Python+AI 全栈课」+「agent 框架该从哪入手」

---

## 一、先说结论

**课程目录不是学习路径。** 那套课的目标是「让你什么都能干」（数据分析、Web、爬虫、AI 全包），你的目标是「AI 应用后端 / agent 方向」。所以：

- 前 1/3（语法 + 面向对象 + 文件/模块）—— 认真学
- 两个专题（httpx / asyncio）—— 必须补
- 后面 2/3（数据分析 / Web / 机器人 / 爬虫）—— 全跳

预计 20 小时能过完你需要的那部分，剩下的时间给 M5 手写 loop。

---

## 二、黑马课取舍表

### ✅ 必学（约 15h）

| 模块 | 学到什么程度 |
|---|---|
| 基础语法 | 变量、条件、循环、函数、list / dict / set / tuple |
| 函数进阶 | 默认参数、*args/**kwargs、作用域、lambda、sorted(key=) |
| 面向对象 | 类、继承、__init__、__str__、封装 |
| 异常 | try/except/finally、自定义异常（对应你 Java 的 BusinessException） |
| 文件与 JSON | open、with、json.load/dump、pathlib |
| 模块与包 | import、__init__.py、venv / uv |
| 类型注解 | list[int]、Optional、dataclass（写 tool schema 时天天用） |
| 推导式 / 生成器 | 列表/字典推导、yield（浅） |
| 装饰器 | 只求看懂 @tool、@retry 这类写法，不要求自己写复杂的 |
| 上下文管理器 | with 背后的 __enter__ / __exit__ |

### 🟡 必补专题（约 5h，课程里通常讲得浅）

| 专题 | 为什么 | 学到什么程度 |
|---|---|---|
| **httpx** | 调 LLM API 的基本功 | 发 POST、带 header、读 JSON、超时、异常 |
| **asyncio** | 并发调多个工具 / 并发跑 eval | async/await、asyncio.gather、超时；不学事件循环底层 |
| pytest + logging | 写 eval 脚本时要用 | 断言、logging.basicConfig |

### ❌ 直接跳过

| 模块 | 为什么跳 |
|---|---|
| **数据分析**（numpy / pandas / matplotlib） | 岗位不做数据分析；处理评测数据时现查 read_csv 就够 |
| **Web 应用**（Django / Flask / FastAPI 完整项目） | 你已有 Spring Boot + Vue 全栈项目，Python Web 对你是零增量 |
| **网络机器人**（图灵 / QQ / 微信机器人） | 玩具级，第三方 API 大多已失效；学到的 HTTP + JSON 在 httpx 那节已覆盖 |
| **爬虫** | 除非要自己造语料，否则用不上，还容易踩反爬与合规坑 |
| **机器学习 / 深度学习** | 你做「用模型」，不做「训模型」 |
| **Streamlit** | 30 分钟了解它能干什么即可；你的项目已有 Vue 前端，不需要它做 demo |

---

## 三、20 小时速通顺序（跳着看，别从头播到尾）

| 顺序 | 内容 | 时长 |
|---|---|---|
| 1 | 基础语法（会 C++/Java 可 2 倍速） | 3h |
| 2 | 函数进阶 + 面向对象 + 异常 | 3h |
| 3 | 文件 / JSON / 模块 / venv | 2h |
| 4 | 类型注解 + dataclass + 推导式 | 2h |
| 5 | 生成器 + 装饰器 + with（看懂即可） | 3h |
| 6 | httpx 调一次真实 API | 2h |
| 7 | asyncio：并发发 5 个请求 | 3h |
| 8 | pytest 写 3 个测试 + logging | 2h |

**关键**：第 4 步之后就开始写 M5 的 loop 骨架，遇到不会的再回来查章节 —— 项目驱动比刷完课有效 10 倍。

---

## 四、Agent 框架：不是「哪个最好」，而是「什么时候用哪个」

2026 年中的生态大致是（star 数量级）：

| 框架 | 定位 | 适合谁 | 你现在要不要碰 |
|---|---|---|---|
| **Spring AI** | Java 生态，你已在用 | 你 | ✅ 已在用 |
| **smolagents**（HuggingFace） | 核心约 1000 行，code-as-action | 想读懂框架内部的人 | ✅ 寒假读源码，首选 |
| **LangGraph** | 状态图 / 工作流，生产级 | 复杂多步、要 checkpoint | ⏳ 2 月后看概念 |
| **OpenAI Agents SDK** | 最简 API + handoff | 绑定 OpenAI、多 agent 转交 | ❌ 暂时不用 |
| **CrewAI** | 角色协作，最易上手 | 多角色流水线 | ❌ 任务形态不匹配 |
| **PydanticAI** | 类型安全、结构化输出 | 强 schema 约束 | 🟡 可看 1 小时 |
| **Claude Agent SDK** | 安全、子 agent、computer use | 桌面/浏览器 agent | ❌ 暂时不用 |
| **Dify / Coze / n8n** | 低代码平台 | 非程序员 / 快速验证 | 🟡 体验 2 小时，不写进简历 |
| **MCP** | **协议，不是框架** | 工具标准化 | ⏳ M9 再学 |

### 你的顺序（照这个走，不会乱）

```
2027.01 寒假   M5：手写 loop（纯标准库 + httpx + pydantic，禁止用框架）
                 ↓ 亲手实现：while 循环、tool_calls 解析、错误回填、步数上限
2027.02       读 smolagents 源码（约 1000 行）
                 ↓ 对照自己的 loop：它多封装了什么？code-as-action 与 JSON tool call 差在哪？
2027.03       （可选）LangGraph 概念 1 天：状态图、checkpoint、human-in-the-loop
                 ↓ 只理解范式，不写项目
之后          按需：CrewAI / Dify 只在看到具体需求时再看
```

### 为什么是这个顺序

1. **先手写，再读框架**：不手写一遍，你不知道框架替你做了什么，读源码只能读出「哦它调了个 API」。
2. **读薄的，不读厚的**：smolagents 核心 1000 行能通读；LangChain 几十万行，读了只会更乱。
3. **框架会过期，范式不会**：while + tool_calls + 状态这套东西十年不变，LangChain 的 API 半年一改。
4. **面试差距**：说「我手写过 agent loop，也读过 smolagents 源码，知道它在哪一层封装」> 说「我会 LangChain」。

---

## 五、一句话原则

> **Python 只学「能写脚本 + 读得懂 agent 代码」的量；框架只学「能解释它封装了什么」的深度。**

多出来的时间，全部投给 M5 那个 200 行的 loop —— 那才是简历上真正值钱的东西。