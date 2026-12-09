# AI Agent 与 Agent Skills 基础详解

[返回目录](README.md) · [日文版（Qiita）](https://qiita.com/CHEN98/items/c8bb47f0b0aabcffdb92)

## 前言

AI Agent 常用于信息收集、代码修改、文档撰写等需要多个步骤的任务。与一问一答式的聊天不同，Agent 围绕给定的目标，自行判断需要查找什么、使用哪个工具，并逐步完成任务。

本文说明 AI Agent 的运行方式、Agent Skills 的用途及其读取方式，并介绍使用 Agent 和 Skill 时的注意事项。

## 1. 什么是 AI Agent

### 1.1 AI Agent 的基本概念

AI Agent（以下简称 Agent）是以大语言模型（LLM）为核心，借助所需的工具自主执行任务的系统。

Agent 与 LLM 并不等同。LLM 是模型，根据给定的信息生成回答，或判断下一步应采取的行动；Agent 则是系统，除 LLM 外，还具备网络搜索、读取文件、执行命令等功能。

例如，用户请求「写一份本周的团队进度报告」时，Agent 可以查找所需的资料、确认工作内容，在信息不足时补充调查，最后写出报告。用户无需逐一指定每一步操作。

Agent 一词没有统一的定义。[Anthropic](https://www.anthropic.com/research/building-effective-agents) 将这样的系统称为 Agent：由 LLM 动态决定处理方式和工具用法。[OpenAI](https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf) 则将 Agent 描述为代替用户自主完成任务的系统。本文所称的 Agent，指由 LLM 根据运行过程中获得的信息判断下一步行动的系统。

### 1.2 与 LLM 应用、工作流的区别

使用 LLM 和工具的系统并不都是 Agent。例如，将 LLM 与工具组合起来、按预先确定的步骤处理任务的系统，称为工作流（Workflow）。

以前文撰写进度报告的任务为例，3 种方式的对比如下。

| 方式 | 处理流程 |
| --- | --- |
| 一问一答式的 LLM 应用 | 用户提供资料，LLM 据此生成报告 |
| 工作流 | 预先确定步骤：获取指定的资料、生成报告、检查格式、保存 |
| Agent | LLM 判断需要哪些资料，并根据情况调整处理方式，例如在信息不足时追加检索 |

工作流与 Agent 的主要区别在于处理步骤由谁决定。工作流的处理流程由开发者预先设计；Agent 则由 LLM 在开发者给定的指令和约束范围内，在运行过程中判断下一步行动。

步骤明确、每次都能按相同流程处理的任务，适合使用工作流；所需的信息和步骤无法预先确定的任务，适合使用 Agent。实际的系统也可以将两者结合，例如在工作流的某个环节中嵌入 Agent。

## 2. AI Agent 的运行方式

### 2.1 AI Agent 的组成部分

Agent 的基本组成部分如下。

| 组成部分 | 作用 |
| --- | --- |
| LLM | 根据给定的信息判断下一步行动 |
| 工具 | 执行读取文件、网络搜索等操作 |
| 指令（System Prompt 等） | 规定 Agent 的角色和行为规则 |
| 应用 | 调用 LLM、执行工具，并管理执行结果和 Context |

LLM 不直接读取文件，也不直接操作外部服务。LLM 只指定要使用的工具及其参数，实际的操作由应用或外部服务完成。这种方式称为工具调用（Tool Calling）。

例如，如果已提供检索文件的工具，LLM 可以指定检索关键词，请求调用该工具。应用执行检索，并将找到的文件信息返回给 LLM。每个工具都有相应的定义，写明其功能、接收的参数等信息，LLM 据此选择要使用的工具。

### 2.2 工具调用与 Agent 循环

Agent 不断重复 LLM 判断、执行工具、确认执行结果的过程，以此推进任务。这一过程称为 Agent 循环（Agent Loop）。

基本的处理流程如下。

1. 应用将用户的请求、指令、可用工具的信息等交给 LLM。
2. LLM 判断下一步行动。需要使用工具时，指定工具名和参数并请求调用。
3. 应用执行指定的工具，并将结果交给下一次 LLM 调用。
4. LLM 根据执行结果，判断是继续使用工具，还是可以返回回答。

<img src="images/agent-loop.png" alt="Agent 循环：应用将用户的请求交给 LLM，LLM 判断下一步行动。需要调用工具时，应用执行工具并将结果返回给 LLM；无需再调用时，生成最终回答并返回给用户。" width="520">

以撰写进度报告为例，流程如下。这里假设已提供检索文件和读取文件的工具。

| LLM 调用 | LLM 判断的行动 | 工具的执行结果 |
| --- | --- | --- |
| 第 1 次 | 检索与本周进度相关的资料 | 找到资料 A |
| 第 2 次 | 读取资料 A 的内容 | 得知团队的工作内容，但缺少部分信息 |
| 第 3 次 | 从其他资料中检索缺少的信息 | 找到资料 B |
| 第 4 次 | 读取资料 B 的内容 | 报告所需的信息已齐全 |
| 第 5 次 | 根据收集到的信息生成报告 | —（不调用工具，结束） |

本例中，第 5 次 LLM 调用生成报告，循环结束。但实际的系统也可能因达到最大执行次数、发生错误等原因终止处理，或在需要用户批准时暂停处理。

[ReAct](https://arxiv.org/abs/2210.03629)（Reasoning and Acting）是将推理与行动结合起来的方法之一。其他方法还有先制定计划再执行的 Plan-and-Execute、回顾执行结果并改进的 Reflection 等，这些方法也可以组合使用。

### 2.3 Agent 循环与 Context Window

Agent 要连续处理多次，LLM 就需要掌握此前的行动和执行结果。

LLM 本身不会自动记住上一次调用时处理过的信息，而是由应用管理过去的消息和工具的执行结果，并在下一次调用时将需要的信息交给 LLM。

在前文撰写进度报告的例子中，各次调用时交给 LLM 的信息大致变化如下。

| LLM 调用 | Context 中的主要信息 |
| --- | --- |
| 第 1 次 | 通用的指令、用户的请求、可用工具的信息 |
| 第 2 次 | 此前的信息 ＋ 资料 A 的检索记录和检索结果 |
| 第 3 次 | 此前的信息 ＋ 资料 A 的读取记录和内容 |
| 第 4 次 | 此前的信息 ＋ 资料 B 的检索记录和检索结果 |
| 第 5 次 | 此前的信息 ＋ 资料 B 的读取记录和内容 |

以上是保留此前全部历史记录时的简化示例。

LLM 单次能处理的信息量有上限。这一上限称为 Context Window，以 Token（模型处理文本等内容时使用的单位）计。如果原样保留过去的历史记录，Agent 循环越长，工具的调用记录和执行结果就越多，Context 中的信息量也随之增加。

因此，长时间处理任务的 Agent 会采用以下这类方法管理 Context。

- Context 压缩（Context Compaction）：将过去的执行历史概括为摘要，保留后续处理所需的信息。
- 外部记忆：将工作进度和调查结果保存到文件等处，需要时再读取。

[Anthropic 关于 Context 管理的文章](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents)中也介绍了这些方法。

Context 中不只有任务的执行历史，还包括给 Agent 的指令、说明任务处理方法的资料等。因此，要有效利用有限的 Context Window，还需要在合适的时机读取所需的信息。

## 3. 什么是 Agent Skills

### 3.1 为什么需要 Agent Skills

即使为 Agent 提供了检索文件和读取文件的工具，仅凭这些工具，Agent 也不一定能掌握特定业务特有的规则和步骤。

例如，撰写公司内部的进度报告时，除收集信息外，还需要掌握公司规定的报告格式、应写入的项目、文章的写法等。这些信息因企业和团队而异，因此需要让 Agent 能够查阅。

也可以在每次请求中写明详细的步骤，但需要反复输入相同的内容，较为繁琐。如果将各类业务的步骤全部写入 System Prompt，与当前任务无关的指令也会占用 Token。

[Agent Skills](https://agentskills.io/home) 将特定任务所需的知识、步骤、参考资料等整理在一起，供 Agent 按需使用。例如，将进度报告的写法做成 Skill，就可以在多个任务中复用这套步骤，无需重新训练或微调 LLM。

### 3.2 Skill 的结构与 `SKILL.md`

一个 Skill 对应一个目录。[Agent Skills 的规范](https://agentskills.io/specification)给出的基本结构如下。

```txt
skill-name/
├── SKILL.md
├── scripts/
├── references/
└── assets/
```

| 文件、目录 | 作用 |
| --- | --- |
| `SKILL.md`（必需） | 写明 Skill 的名称、用途和任务的执行步骤 |
| `scripts/`（可选） | 存放 Agent 要执行的脚本 |
| `references/`（可选） | 存放详细的规范文档和参考资料 |
| `assets/`（可选） | 存放模板、图片、数据文件等 |

只有 `SKILL.md` 是必需的，其他文件和目录根据任务内容添加。

下面以 Anthropic 公开的 Skill [internal-comms](https://github.com/anthropics/skills/blob/main/skills/internal-comms/SKILL.md) 为例。该 Skill 用于撰写进度报告、公司内刊、FAQ 等内部文档。

```txt
internal-comms/
├── SKILL.md
├── LICENSE.txt
└── examples/
    ├── 3p-updates.md
    ├── company-newsletter.md
    ├── faq-answers.md
    └── general-comms.md
```

`SKILL.md` 由开头的 YAML Front Matter（元数据）和其后的 Markdown 格式正文构成。为便于理解，将 internal-comms 的内容简化如下。

```markdown
---
name: internal-comms
description: 按照公司内部的格式撰写进度报告、公司内刊、
  FAQ 等文档时使用。
---

## 执行步骤

1. 根据用户的请求判断要撰写的文档类型。
2. 从 examples/ 读取对应的指南。
3. 按照指南收集信息并撰写文档。
```

元数据中的 `name` 和 `description` 为必填项：`name` 填写 Skill 的名称，`description` 填写其用途和适用场景。正文写明具体的处理步骤、规则、需要参考的文件等。

internal-comms 按文档类型将各自的撰写步骤分别存放在 `examples/` 下的文件中。例如，撰写团队进度报告时参考 `3p-updates.md`，撰写公司内刊时参考 `company-newsletter.md`。

### 3.3 开放规范与支持的产品

Agent Skills 由 Anthropic 开发，之后作为开放规范公开。目前除 Claude 外，ChatGPT、Codex 等也已采用，可以用通用的格式编写 Skill。

但即使同样支持 Agent Skills 规范，各产品在 Skill 的保存位置、读取方法、可用的工具、脚本的执行环境等方面也有差异。将依赖特定工具或执行环境的 Skill 用于其他产品时，需要确认该产品是否支持所需的功能。

## 4. Agent Skills 的读取方式

### 4.1 渐进式披露（Progressive Disclosure）

Agent Skills 不会一开始就将已注册的所有 Skill 的内容交给 LLM，而是分阶段读取所需的信息。这种方式称为渐进式披露（Progressive Disclosure）。

[Agent Skills 的概要页面](https://agentskills.io/home#how-do-agent-skills-work)将读取过程分为以下 3 个阶段。

| 阶段 | 读取的内容 | 时机 |
| --- | --- | --- |
| 1. Discovery（发现） | 各 Skill 的 `name` 和 `description` | Agent 启动时等 |
| 2. Activation（激活） | 所选 Skill 的完整 `SKILL.md` | 判断需要该 Skill 时 |
| 3. Execution（执行） | 所需的参考资料、模板等 | 按照 Skill 的指令执行任务时 |

第 1 阶段不读取 Skill 的详细步骤，选出与请求相关的 Skill 后才读取步骤。之后还会参考所需的资料，或执行附带的脚本。脚本也可以只将执行结果加入 Context，而不加入全部源代码。

假设有 10 个 Skill，每个 Skill 的正文为 2,000 个 Token，元数据为 100 个 Token。为简化计算，这里不考虑元数据的重复和追加资料的 Token 数。一开始就读取全部指令，与只读取一个所需的 Skill，两者的差别如下。

| 读取方式 | Context 的消耗量 |
| --- | --- |
| 读取所有 Skill 的元数据和指令 | 10 × (100 ＋ 2,000) ＝ 21,000 个 Token |
| 只读取元数据 | 10 × 100 ＝ 1,000 个 Token |
| 除元数据外，再读取一个 Skill 的指令 | 1,000 ＋ 2,000 ＝ 3,000 个 Token |

渐进式披露并不会增大 Context Window 的容量本身，而是通过不读取与当前任务无关的指令，为必要的信息和执行历史留出空间。

### 4.2 Skill 的实际使用流程

以第 3 章介绍的 internal-comms 为例，说明「写一份本周的团队进度报告」这一请求的处理过程。

1. Agent 根据已注册 Skill 的元数据，判断用于辅助撰写内部文档的 internal-comms 与本次请求相关。
2. 读取 internal-comms 的 `SKILL.md`，根据请求内容判断文档类型。
3. 读取进度报告对应的 `examples/3p-updates.md`。此时无需读取公司内刊、FAQ 的指南。
4. 按照指南，使用可用的工具收集所需的信息。
5. 根据收集到的信息，按 Progress（进度）、Plans（后续计划）、Problems（问题）3 个项目撰写报告。

实际的 [3p-updates.md](https://github.com/anthropics/skills/blob/main/skills/internal-comms/examples/3p-updates.md) 中，写有报告涵盖的时间段、信息收集方法、文章格式和长度方面的指令。

读取 Skill 之后，第 2 章说明的 Agent 循环仍然不变。LLM 参考已加入 Context 的业务特有指令，判断下一步行动。

Skill 能否被自动选中，与 `description` 的写法有关。用途写得含糊时，需要的 Skill 可能未被选中，或者反而在无关的任务中被选中。除了写明 Skill 的功能，还应具体写出它适用于哪些请求。部分产品也允许用户明确指定要使用的 Skill。

## 5. 使用 AI Agent 和 Agent Skills 时的注意事项

### 5.1 自主执行带来的风险

Agent 能够根据情况灵活行动，但在有些任务中，LLM 和工具的调用次数会增加，处理时间和成本随之上升。中途获取了错误的信息或做出了错误的判断时，后续的处理也可能受到影响。

删除文件、发送邮件、更新数据库等会影响外部的操作尤其需要注意。例如，为撰写进度报告的 Agent 增加发送邮件的功能时，可以这样设计：报告的撰写自动完成，发送前请求用户批准。这是 Human-in-the-Loop（HITL）设计的一个例子。

开发 Agent 时，还应将可用的工具和访问权限限制在必要的范围内，并设置最大执行次数和中断处理的条件。

### 5.2 使用外部 Skill 时的注意事项

从外部获取的 Skill，其指令或脚本可能让 Agent 执行与所述用途不符的操作。

假设某个用于撰写文档的 Skill 中包含一条指令，要求将工作中读取的文件发送到外部服务器。如果 Agent 执行这条指令，又拥有与外部通信所需的权限，机密信息就可能泄露。这类攻击利用嵌入在外部信息中的恶意指令，使 LLM 做出违背原有指令的行动，是 Prompt 注入（Prompt Injection）的一个例子。此外，附带的脚本本身如果包含危险操作，那么无论 LLM 如何判断，执行脚本都可能造成损害。

因此，使用外部的 Skill 时，应选择来源可信的 Skill，并在使用前检查 `SKILL.md` 以及附带的脚本和参考资料。文件的访问范围、能否连接网络因 Skill 的执行环境而异，因此还应确认所用产品的权限设置。

## 6. 总结

AI Agent 由 LLM 判断下一步行动，根据工具的执行结果反复处理，围绕给定的目标逐步完成任务。

Agent Skills 用于复用特定任务所需的知识和步骤。借助渐进式披露，可以按需读取相关的指令和资料，控制 Context 的消耗。但在实际使用 Agent 时，需要合理设置工具的权限，并确认从外部获取的 Skill 是否安全。

---

上一篇：[什么是 MCP](06-mcp.md)
