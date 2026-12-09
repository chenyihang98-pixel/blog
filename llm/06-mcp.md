# 什么是 MCP

[返回目录](README.md) · [日文版（Qiita）](https://qiita.com/CHEN98/items/578b188526aa853b73e4)

## 前言

向 LLM 提问「告诉我东京明天的天气」，LLM 能理解问题的意图并生成回答，但仅靠 LLM 本身未必能获取最新的天气预报。要准确回答，需要从提供天气预报的外部服务获取信息。

LLM 要参考外部信息或使用服务的功能，就需要与外部的工具和系统连接。MCP（[Model Context Protocol](https://modelcontextprotocol.io/)）是一种协议，用通用的规则连接 AI 应用与外部的工具和系统。

本文以天气预报为例，说明需要 MCP 的背景、MCP Server 提供的功能和连接方式，以及 MCP 与 Function Calling 的关系。

## 为什么需要 MCP

要让 LLM 查询天气预报，需要一个获取天气信息的工具。但仅准备好工具，各种 AI 应用未必能用同一种方法使用它。通过 LLM 的 Function Calling 功能调用工具时，[OpenAI](https://developers.openai.com/api/docs/guides/function-calling)、[Anthropic](https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview)、[Google](https://ai.google.dev/gemini-api/docs/function-calling) 等各家 LLM 提供商定义工具的方法和传递调用结果的方式各不相同。

因此，要让同一个天气工具支持多个 LLM / API，就需要按各家的规范分别准备工具定义和调用逻辑。图 1 简化展示了这一状况：为应对这些差异，同一种工具连接要按各家的规范分别实现。

![图 1：按 OpenAI、Anthropic、Google 的规范，把同一个天气工具写 3 遍](images/mcp-spec-before.png)

MCP（Model Context Protocol）就是为此在工具提供方与 AI 应用之间设立的通用连接规则。

在 MCP 中，工具以 MCP Server 的形式公开，AI 应用（Host）内置的 MCP Client 以通用的协议与 Server 通信。因此，支持 MCP 的 Host 只要能连接到 Server，就能使用同一个 MCP Server 提供的工具。图 2 展示了这种结构：天气工具作为 MCP Server 公开，供多个 AI 应用使用。

![图 2：3 个 AI 应用（Host）通过 MCP 连接到同一个天气 MCP Server，各 Host 分别使用 OpenAI、Anthropic、Google 的 LLM API](images/mcp-shared-server.png)

如图 2 所示，MCP 统一的是 AI 应用（Host）中的 MCP Client 与 MCP Server 之间的通信方式。各家 LLM API 和 Function Calling 的规范本身并未因此统一，仍由 Host 按所用 LLM 的 API 做相应的处理。这一点在后文的「MCP 与 Function Calling 的关系」中详细说明。

## MCP Server 提供的 3 种功能

MCP Server 主要可以向客户端公开 **Tools、Resources、Prompts** 这 [3 种功能](https://modelcontextprotocol.io/specification/2026-07-28/server)。它们提供的内容不同，由谁决定是否使用也不同。

### 1. Tools（工具）

Tools 用于执行外部操作，例如向外部 API 发送请求、查询数据库、创建或更新文件。

LLM 根据工具的说明和参数判断使用哪个工具，但并不直接调用 MCP Server，而是由 Host 中的 MCP Client 向 Server 发送请求，再把返回的结果交给 LLM。

**示例：**

假设天气 MCP Server 提供了名为 `get_forecast(city, date)` 的 Tool。用户提问「告诉我东京明天的天气」，LLM 判断需要最新的预报，便要求 Host 调用该 Tool。MCP Client 向 Server 发送请求，Server 从天气 API 获取预报并作为结果返回。

### 2. Resources（资源）

Resources 用于提供数据和信息，供 AI 应用读取。它把文件内容、数据库记录、外部服务持有的信息等公开为可用 URI 标识的资源。

Tools 用于执行操作，Resources 提供的则是信息本身。何时读取 Resources 并交给 LLM，基本上由 Host 等应用一方判断。

**示例：**

假设天气 MCP Server 公开了名为 `weather://tokyo/today` 的 Resource。读取该 Resource，可以获取东京今天的天气、气温、降水概率等数据。Host 按需读取这些信息，作为 Context 交给 LLM。

### 3. Prompts（提示词）

Prompts 是 MCP Server 提供的 Prompt 模板，用于复用常用的指令。模板可以设置参数，并根据输入的值生成相应的消息。

与 Tools 不同，Prompts 基本上由用户在 Host 的界面上选择使用。

**示例：**

假设天气 MCP Server 提供了名为 `summarize_weather(city, date)` 的 Prompt。用户选择该模板并输入「城市：东京」「日期：明天」后，会生成指令「请简要总结东京明天的天气，包括气温、降水概率和穿衣建议」，并添加到对话中。LLM 按该指令回答，必要时可以使用 Tools 获取最新的天气信息。

归纳起来，**Tools 用于「执行操作」，Resources 用于「提供数据」，Prompts 用于「提供指令模板」**。并非所有 MCP Server 都必须实现全部 3 种，按用途提供所需的功能即可。

## MCP Host、Client、Server 的关系

MCP 采用「[客户端-服务器架构](https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture)」，由 **Host、Client、Server** 3 个角色协作。

### 1. Host（主机）

Host 是用户直接操作的 AI 应用，例如 [Claude Desktop](https://claude.com/download)，以及带有 AI 功能并支持 MCP 的 IDE。

Host 管理与 LLM 的交互，通过内部的 MCP Client 连接到 Server，并根据用户的请求调整所使用的信息和功能。

### 2. Client（客户端）

Client 是在 Host 内部运行、负责与 MCP Server 通信的组件。它确认 Server 公开了哪些功能，发送请求，并把返回的结果交给 Host。

基本上，1 个 Client 负责与 1 个 Server 的连接。因此，Host 使用多个 Server 时，需要管理与每个 Server 对应的 Client。

### 3. Server（服务器）

Server 是提供 Tools、Resources、Prompts 等功能的程序。它接收 Client 的请求，按需访问外部 API、数据库等，再把结果返回给 Client。

例如，提供天气预报的 MCP Server 负责从天气 API 获取信息，并以 Host 可以使用的格式返回。

### 示例：查询东京明天的天气

用户向 AI 应用提问「告诉我东京明天的天气」时，处理流程如下。

1. **Host：** 接收用户的问题，与 LLM 协作，判断回答需要哪些信息。
2. **Client：** LLM 判断需要获取天气信息后，Client 按 Host 的指令向 MCP Server 发送请求。
3. **Server：** 接收请求，从天气 API 获取东京明天的预报，并把结果返回给 Client。
4. **Client → Host：** Client 把收到的结果交给 Host，Host 再把这些信息提供给 LLM。
5. **Host：** LLM 根据获取的信息生成回答，Host 将回答显示给用户。

各角色的分工如下：**Host 管理整个 AI 应用，Client 负责 MCP 的通信，Server 提供外部的功能和数据**。

## MCP Server 的连接方式

MCP Client 与 MCP Server 通过称为「传输」的通信方式收发 MCP 消息。[标准的方式](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports)有 **stdio** 和 **Streamable HTTP** 2 种。

### 1. stdio（Standard Input / Output）

stdio 方式下，Host 在本地环境中把 MCP Server 作为独立进程启动，并通过标准输入（stdin）和标准输出（stdout）与其通信。Client 的消息经 stdin 发送给 Server，Server 的响应经 stdout 返回。

这种方式主要适合在 PC 上运行的 AI 应用使用本地文件、程序等的场景。

**示例：在本地运行的天气 MCP Server**

预先在 Host 的配置中添加启动天气 MCP Server 的命令。Host 用该命令在 PC 上启动 Server，MCP Client 与 Server 通过 stdin、stdout 通信。用户提问「告诉我东京明天的天气」时，Server 返回从天气 API 获取的预报。

### 2. Streamable HTTP

Streamable HTTP 方式下，MCP Server 作为独立的 HTTP 服务启动，Client 通过 URL 连接。Client 用 HTTP POST 发送请求，Server 以 JSON 格式的响应返回结果，或按需通过 SSE（Server-Sent Events）流式返回结果。

这种方式主要适合 MCP Server 部署在云端或公司内部服务器等处、需要通过网络使用的场景，也可以用于多个 AI 应用连接同一个 Server 的结构。

**示例：部署在云端的天气 MCP Server**

在云端启动天气 MCP Server，并公开连接用的 URL。AI 应用指定该 URL 连接 Server，发送获取东京天气预报的请求。Server 从天气 API 获取信息，通过 HTTP 返回结果。

### 两种连接方式的区别

| 比较项目 | stdio | Streamable HTTP |
|---|---|---|
| Server 的运行位置 | 与 Host 相同的本地环境 | 本地或远程的服务器 |
| 连接方法 | stdin / stdout | HTTP |
| 主要用途 | 连接本地的工具或文件 | 连接云端或公司内部服务器上的服务 |
| 连接时指定的内容 | 启动命令和参数 | 连接目标的 URL |

两者的区别主要在于 Server 的部署位置和通信手段。**stdio 适合本地环境中的进程间通信，Streamable HTTP 适合基于 HTTP 的服务间通信**。选择哪一种，应根据 MCP Server 的部署位置和使用环境判断。各 Host 支持的连接方式不同，因此还应确认要使用的 Host 支持哪种方式。

即使连接方式不同，MCP Server 提供的 Tools、Resources、Prompts 的作用也不变。以前使用的 HTTP+SSE 属于旧方式，现在定义为标准 HTTP 传输的是 Streamable HTTP。

使用他人公开的 MCP Server 时，应在连接前确认提供方。原因在于，采用 stdio 时，Server 的程序在自己的 PC 上运行；即使采用 Streamable HTTP，Server 返回的内容也会交给 LLM。

## MCP 与 Function Calling 的关系

MCP 和 Function Calling 都用于 LLM 使用外部工具的场景，但作用不同。**Function Calling 让 LLM 选择工具并请求调用，MCP 是连接 AI 应用和外部工具的协议**。因此，两者可以组合使用。

### 什么是 Function Calling

Function Calling 是这样一种功能：LLM 判断需要使用外部工具时，以结构化的格式向应用返回工具名和参数。

例如，用户提问「告诉我东京明天的天气」时，LLM 判断需要获取天气，便指定工具名 `get_forecast` 以及城市、日期等参数，请求调用。

但 LLM 本身并不执行程序。Host 收到 LLM 的调用请求后执行实际的操作，再把结果交回 LLM。

### 两者的区别

| 比较项目 | Function Calling | MCP |
|---|---|---|
| 定位 | LLM API 提供的功能 | 连接 AI 应用和外部服务的协议 |
| 主要作用 | LLM 选择要使用的工具和参数，并请求调用 | MCP Client 确认 Server 的功能，用标准的方法发送请求并接收结果 |
| 主要涉及的环节 | Host 与 LLM 之间的交互 | MCP Client 与 MCP Server 之间的交互 |
| 实际的操作 | Host 接收调用请求后执行操作 | MCP Server 接收请求后执行操作 |

### 两者如何组合使用

以天气 MCP Server 提供 `get_forecast` 这一 Tool 为例，Function Calling 与 MCP 组合使用时，处理流程如图 3 所示。

![图 3：用户、LLM、Host、天气 MCP Server 之间的交互。Host 与 LLM 之间是 Function Calling，Host 内的 MCP Client 与 Server 之间是 MCP，共 5 个步骤，从 ① 获取工具信息到 ⑤ 传递结果](images/mcp-fc-flow.png)

1. **获取工具信息：** Host 中的 MCP Client 从 Server 获取 `get_forecast` 的说明和参数信息。
2. **提供给 LLM：** Host 按所用 LLM API 接受的格式，把获取的 Tool 信息交给 LLM。
3. **选择工具：** LLM 根据用户的问题判断使用 `get_forecast`，并向 Host 返回调用请求，其中指定了城市、日期等参数。
4. **向 Server 发送请求：** Host 收到调用请求后，通过 MCP Client 请求 MCP Server 执行 Tool。
5. **传递结果：** Server 从天气 API 获取信息并返回给 Client。Host 把结果交给 LLM，由 LLM 生成最终的回答。

两者的关系是：**LLM 通过 Function Calling 决定「用哪个工具、用什么参数」，Host 通过 MCP 连接提供该工具的 Server 并接收执行结果**。

## 总结

MCP（Model Context Protocol）是一种开放协议，用通用的规则连接 AI 应用与外部的工具和数据。需要掌握的要点有以下 5 个。

- **需要 MCP 的原因：** AI 应用与外部服务的连接如果各自单独实现，连接对象越多，开发和维护的负担就越重。MCP 提供通用的连接规则，减轻这一负担。
- **MCP Server 提供的 3 种功能：** Tools 提供执行外部操作的功能，Resources 提供可供参考的数据，Prompts 提供可复用的指令模板。
- **Host、Client、Server 的角色：** Host 是用户操作的 AI 应用，Client 是负责 MCP 通信的组件，Server 是提供工具、数据等的程序。
- **MCP Server 的连接方式：** 有与本地进程通信的 stdio，以及通过 HTTP 连接的 Streamable HTTP，根据使用环境和结构选用。
- **与 Function Calling 的关系：** Function Calling 让 LLM 选择要使用的工具和参数并请求调用，MCP 负责 Host 与 Server 之间的通信。两者作用不同，因此可以组合使用。

借助 MCP，AI 应用可以用通用的方法使用外部的数据和功能，开发者准备一次 MCP Server，即可在多个支持 MCP 的应用中使用。开发以连接外部服务为前提的 AI 应用时，MCP 是有用的基础。

---

上一篇：[Prompt 的基本结构与提示词工程的演变](05-prompt.md)

下一篇：[AI Agent 与 Agent Skills 基础详解](07-agent.md)
