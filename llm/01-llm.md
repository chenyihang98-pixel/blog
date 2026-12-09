# 什么是 LLM：发展历程、工作原理与训练过程

[返回目录](README.md) · [日文版（Qiita）](https://qiita.com/CHEN98/items/9c534d12b8ecd595a1d2)

## 前言

自 2022 年 11 月 [ChatGPT](https://openai.com/index/chatgpt/) 发布以来，生成式 AI 迅速普及，广泛用于写作、翻译、编程等场景。这类文本生成服务的基础是 LLM（Large Language Model：大语言模型）。

开发基于 LLM 的应用时，了解模型如何处理输入、如何生成回答，有助于理解其特性和局限。

本文围绕以 GPT 为代表的、基于 Transformer 的自回归语言模型，依次说明语言模型的发展、文本生成的原理和模型的训练过程。文中不深入数学公式和实现细节，同时涵盖 RAG、AI Agent 等周边技术，以梳理 LLM 的全貌。

## 1. 什么是 LLM

### 1.1 什么是语言模型

语言模型（Language Model）是对词或 Token 序列的概率建模的模型。Token 是模型处理文本时的基本单位。

以「今天在下雨，所以把伞」为例，后面接「带上」或「撑开」比较自然，接「吃掉」的可能性则很低。GPT 这类语言模型根据此前的上下文，计算下一个 Token 的概率。

LLM 是一种语言模型，采用以大量数据训练的大规模神经网络。除生成文本外，还可用于回答问题、翻译、摘要、代码生成等多种任务。

### 1.2 为什么称为「Large」

「Large」主要指模型的规模。随着模型规模增大，训练数据量和计算资源也变得重要。

- **参数量**：参数是模型内部通过训练调整的数值。有的 LLM 拥有数十亿、数千亿甚至更多的参数。
- **训练数据量**：训练使用互联网上的文本、书籍、源代码等大量且多样的数据。
- **计算资源**：训练大规模模型需要大量 GPU 等庞大的计算资源。

参数量达到多少才能称为 LLM，并没有统一的标准。模型规模大，性能不一定就高；训练数据的质量、模型的设计、训练方法等也会影响性能。

## 2. 语言模型的演进

目前主流的 LLM 基于 2017 年出现的 Transformer，但语言模型的研究在此之前就已开始。

### 2.1 统计语言模型

传统的统计语言模型先统计特定词语组合在文本中出现的频率，再据此计算下一个词的概率。代表性的方法是 N-gram 模型。

例如，根据前 2 个词计算下一个词概率的模型称为 3-gram（Trigram）模型。但参考的词数增加后，训练数据中出现次数不足的组合也会增多。而且模型只参考有限范围内的词，难以把握整篇文本的上下文。

### 2.2 引入神经网络：RNN 和 LSTM

进入 2000 年代后，基于神经网络的语言模型研究不断推进。把词表示为数值向量后，意思相近的词之间可以共享学到的信息。

RNN（Recurrent Neural Network：循环神经网络）也开始用于处理文本这类序列数据。RNN 按顺序处理词，并把此前的信息作为内部状态传给下一步。

然而，文本变长后，相距较远的词之间的关系就难以学到。为缓解这一问题，1997 年提出的 LSTM（Long Short-Term Memory）引入了用于保持和更新信息的结构。

![RNN 和 LSTM 的结构。上为 RNN，下为 LSTM，两者都把上一步的状态传给下一步。LSTM 内部有多个门。](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/4533726/3e5c5142-e683-4220-b7e6-18c3aba17073.jpeg)

出处：Christopher Olah「[Understanding LSTM Networks](https://colah.github.io/posts/2015-08-Understanding-LSTMs/)」

RNN 和 LSTM 依赖前一步的处理结果，因此还存在难以沿序列方向并行计算的问题。

### 2.3 Attention 的出现

2014 年，有[研究](https://arxiv.org/abs/1409.0473)将 Attention（注意力机制）引入神经机器翻译。

当时基于 RNN 的翻译模型通常把输入句子的信息压缩成一个固定长度的向量，但文本较长时难以充分保留所需的信息。

引入 Attention 后，模型在生成译文的每个词时，可以按不同的权重参考原文的各个部分。此时的模型仍在使用 RNN，而 Attention 后来成为 Transformer 的核心。

### 2.4 Transformer 的出现（2017 年）

2017 年，论文「[Attention Is All You Need](https://arxiv.org/abs/1706.03762)」提出了名为 Transformer 的神经网络架构。

![Transformer 的架构。左为 Encoder，右为 Decoder，由 Multi-Head Attention、Add & Norm、Feed Forward 堆叠而成，最后经 Linear 和 Softmax 得到输出的概率。](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/4533726/6f8fea85-4814-4d0e-9ba0-b15b8457da1d.jpeg)

出处：根据 Vaswani et al.「[Attention Is All You Need](https://arxiv.org/abs/1706.03762)」（2017）的结构图绘制

Transformer 不使用 RNN 那样的循环结构，而是通过 Self-Attention（自注意力机制）捕捉同一序列内各个 Token 之间的关系。

相距较远的 Token 之间也能直接交换信息，训练时还可以并行处理序列中的多个位置。凭借这些特点，Transformer 作为适合大规模训练的架构得到广泛采用。

### 2.5 GPT 系列的发展和 ChatGPT 的出现

Transformer 出现后，先用大量文本预训练、再将模型用于各种语言处理任务的研究不断推进。代表性模型之一是 OpenAI 的 GPT（Generative Pre-trained Transformer）。

| 年份 | 模型/服务 | 主要特点 |
| --- | --- | --- |
| 2018 年 | [GPT-1](https://openai.com/index/language-unsupervised/) | 提出了把预训练模型适配到各个具体任务的方法。 |
| 2019 年 | [GPT-2](https://openai.com/index/better-language-models/) | 扩大了模型规模，表明即使不针对各个任务做额外训练，也有可能应对多种语言处理任务。 |
| 2020 年 | [GPT-3](https://arxiv.org/abs/2005.14165) | 拥有 1750 亿个参数，表明只需输入少量示例、无需更新参数，就能应对各种任务。 |
| 2022 年 | [InstructGPT](https://arxiv.org/abs/2203.02155) | 使用人工撰写的回答示例和对输出的排序训练模型，提高了遵循指令的能力。 |
| 2022 年 11 月 | ChatGPT | 作为可通过对话使用语言模型的服务发布。 |

GPT 系列不仅扩大了模型规模，还不断发展训练方法，使模型生成符合人类指令的回答。

## 3. LLM 的工作原理

以向 GPT 这类基于 Transformer 的自回归 LLM 输入「The capital of Japan is（日本的首都是）」为例，说明从输入到生成的流程。

1. Tokenization：把文本切分成 Token
2. Embedding：把 Token 转换成数值向量
3. Transformer：根据上下文更新每个 Token 的信息
4. Next Token Prediction：预测下一个 Token
5. 把选出的 Token 追加到文本中，重复生成

### 3.1 Tokenization（分词）

首先，Tokenizer（分词器）把输入的文本切分成 Token。

例如，「The capital of Japan is」可以简化地切分如下。

```
The | capital | of | Japan | is
```

Token 不一定与词一致。词的一部分、符号、包含空格的字符串等也可能成为一个 Token。实际的切分方式因 Tokenizer 而异。

切分出的每个 Token 再转换为词表（Vocabulary）中对应的 ID。模型接收的不是原始字符串，而是 Token ID 序列。

### 3.2 Embedding（嵌入）

Token ID 只是用于区分各个 Token 的编号，ID 的大小或差值本身并不表示意思的远近。

因此，需要通过 Embedding 把每个 Token ID 转换成由多个数值组成的向量。

例如，假设「Japan」和「France」各对应一个 Token。两者都是国名，在训练得到的 Embedding 中，意思和用法上的这类共同点有时会体现在向量里。

文本中词的顺序同样重要。「狗追人」和「人追狗」用词相同，意思却不同。Transformer 使用位置嵌入、[RoPE](https://arxiv.org/abs/2104.09864)（Rotary Position Embedding）等方法，把 Token 的位置信息也纳入计算。

### 3.3 Transformer 和 Self-Attention

Embedding 得到的各 Token 向量交由多个 Transformer 块处理。Transformer 的核心之一是 Self-Attention（自注意力机制）。

#### Self-Attention 的作用

词的意思和作用随上下文变化。以下面两个含有英语单词「bank」的句子为例。

- I deposited money at the bank.（我把钱存进了银行。）
- I sat by the river bank.（我坐在河岸边。）

同是「bank」一词，前者指「银行」，后者指「河岸」。

![Self-Attention 的示意图。在 the bank of the river 中，bank 吸收 river 的信息；在 money in the bank 中，bank 吸收 money 的信息。](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/4533726/5979d7c6-d856-4a01-82f8-cd50f74ace36.jpeg)

出处：Cohere「[What Is Attention in Language Models?](https://cohere.com/llmu/what-is-attention-in-language-models)」

Self-Attention 更新某个 Token 的信息时，先计算每个可参考的 Token 的权重，再按权重吸收信息。例如，处理前一句的「bank」时，「deposited」和「money」是区分意思的线索；处理后一句时，线索则是「river」等。

这一计算用到 Query（Q）、Key（K）、Value（V）三个向量，它们都由各 Token 的向量生成。Query 相当于想要参考的信息，Key 相当于用来计算与参考对象相关性的信息，Value 相当于实际汇总的信息。计算时根据 Query 与各个 Key 的相似度求出权重，再对相应的 Value 加权求和。

Multi-Head Attention 由多个参数各不相同的 Attention 头分别完成上述计算，再把结果组合起来。

#### GPT 中的 Self-Attention

原始的 Transformer 由 Encoder 和 Decoder 组成，GPT 则采用没有 Encoder 的结构，称为 Decoder-only。

GPT 使用 Causal Attention（因果注意力机制）。在每个 Token 的位置上，只能参考该 Token 及其之前的 Token 的信息，不能参考其后的 Token 的信息。

这样，训练时也能保证一个条件：模型预测下一个 Token 时，看不到作为预测对象的未来 Token。

#### Transformer 块

Transformer 块除 Self-Attention 外，还包含 FFN（Feed-Forward Network：前馈网络）。

Self-Attention 负责在 Token 之间交换信息，FFN 则对每个位置的向量单独做非线性变换，以转换特征。残差连接（Residual Connection）和归一化（Normalization）使深层网络也能稳定训练。

Transformer 块堆叠多层后，每个 Token 的表示会逐渐反映出与上下文相应的信息。

### 3.4 Next Token Prediction（预测下一个 Token）

Transformer 处理完输入后，根据最后一个位置的向量，计算词表中每个 Token 的分数（Logit）。这些分数经 Softmax 函数转换后，得到下一个 Token 的概率分布。

假设「The capital of Japan is」之后的 Token 得到如下概率分布。

| 下一个 Token 的候选 | 概率 |
| --- | --- |
| Tokyo | 90% |
| Kyoto | 3% |
| Osaka | 2% |
| 其他 | 5% |

※ 概率和 Token 的写法仅为说明原理的示例，并非实际模型的输出。

生成时，根据这一概率分布选择下一个 Token：可以选择概率最高的 Token，也可以按概率采样。

Temperature 是一个设定值，通过调整 Logit 改变采样时的概率分布。取值较低时，选择集中在概率高的候选上；取值较高时，更容易选到多样的候选。

### 3.5 重复预测 Token 以生成文本

假设选中了「Tokyo」，该 Token 就追加到输入的末尾。模型再根据包含新追加 Token 的上下文，继续预测下一个 Token。

```
The capital of Japan is
The capital of Japan is Tokyo
The capital of Japan is Tokyo.
```

这种把已生成的 Token 用于下一次预测的方式，称为自回归（Autoregressive）。

预测和追加不断重复，直到生成表示结束的 Token，或达到生成上限等结束条件。生成的 Token ID 由 Tokenizer 还原成字符串。这种用训练好的模型得到输出的过程，称为推理（Inference）。

## 4. LLM 的训练过程

LLM 的训练大致分为预训练（Pre-training）和后训练（Post-training）。预训练阶段，模型从大量数据中学习语言的规律和知识；后训练阶段则调整模型，以提高其遵循用户指令的能力和回答的质量。

以基于 GPT-3 的 InstructGPT 为例，训练的整体流程如下。

1. 预训练（Pre-training）
2. 有监督微调（SFT）
3. 奖励模型的训练（Reward Modeling）
4. 使用奖励模型的强化学习（RLHF 的优化阶段）

### 4.1 预训练（Pre-training）

预训练使用互联网上的文本、书籍、源代码等大量数据训练模型。GPT 这类自回归模型的训练以预测下一个 Token 为基础。

假设训练数据中有「The capital of Japan is Tokyo.」一句。简化 Token 的切分后，可以构造出如下的输入与正确答案的组合。

| 输入 | 应预测的 Token |
| --- | --- |
| The | capital |
| The capital | of |
| The capital of | Japan |
| The capital of Japan | is |
| The capital of Japan is | Tokyo |
| The capital of Japan is Tokyo | . |

损失函数（Loss Function）用来量化模型给正确 Token 分配的概率有多高。为减小损失，先用反向传播（Backpropagation）计算梯度，再用优化算法更新模型的参数。

正确的 Token 就在原文中，因此无需人工逐个标注正确答案。这种训练方法称为自监督学习（Self-supervised Learning）。在大量文本上反复训练后，模型逐渐掌握语法、词的用法以及各个领域的知识。

完成预训练的模型一般称为基座模型（Base Model）。基座模型具备生成文本的能力，但并非专门用于回答用户的问题或遵循指令。

### 4.2 有监督微调（Supervised Fine-Tuning：SFT）

在 ChatGPT 这类服务中，模型不能只续写文本，还需要返回符合用户指令的回答。

SFT 使用如下的指令与理想回答的组合，对预训练好的模型做额外训练。

| 指令（Instruction） | 回答示例（Response） |
| --- | --- |
| 请告诉我日本的首都。 | 日本的首都是东京。 |
| 请把「Good morning」翻译成日语。 | おはようございます。 |
| 请告诉我在 Python 中获取列表元素个数的方法。 | 使用 `len()` 函数。 |

训练时以指令为输入，更新参数，提高回答示例中下一个 Token 的概率。模型由此学会直接回答问题、按指定格式输出等行为。

### 4.3 奖励模型的训练（Reward Modeling）

SFT 用理想的回答示例训练模型，但同一个问题的合适回答不一定只有一个。即使内容正确，回答也可能不易理解，或详细程度不符合用户的需求。

为评价回答之间的这类差异，InstructGPT 训练了奖励模型（Reward Model）。

例如，假设模型针对「请用一句话告诉我日本的首都」这条指令生成了以下三个回答。

| 候选回答 | 人工评价 |
| --- | --- |
| A：是东京。 | 第 1 名 |
| B：日本的首都是东京。东京也是日本政治和经济的中心。 | 第 2 名 |
| C：是京都。 | 第 3 名 |

其中，A 准确、简洁，也符合「用一句话」的指令。B 的内容本身正确，但包含了指令没有要求的信息。C 回答错误。

如上例所示，由人比较多个回答并排出名次，再用这些数据训练奖励模型。

奖励模型以指令和回答为输入，输出一个分数，表示该回答在多大程度上符合评价者的判断。这样，无需由人直接评价所有回答，也能评价训练过程中生成的回答。

### 4.4 使用奖励模型的强化学习（RLHF 的优化阶段）

RLHF（Reinforcement Learning from Human Feedback）是利用人类反馈改进模型输出的方法。

InstructGPT 利用训练好的奖励模型，按以下流程进一步训练语言模型。

1. 向语言模型给出指令，由其生成回答。
2. 奖励模型评价回答并打分。
3. 用强化学习更新语言模型的参数，使其生成的回答能获得更高的奖励。

这一训练使用了强化学习算法 PPO（Proximal Policy Optimization）。在提高奖励的同时，训练中还加入了惩罚项，以免模型的输出过度偏离 SFT 之后的输出倾向。

RLHF 可以让模型学会人类评价为理想的行为，例如给出符合用户意图的回答、易懂的说明、注重安全性的回答。但奖励模型的评价不一定总是正确，RLHF 也不能完全消除与事实不符的回答。

InstructGPT 的 RLHF 包括两部分：4.3 节介绍的奖励模型训练和本节的强化学习。并非所有 LLM 都采用相同的后训练流程，[DPO](https://arxiv.org/abs/2305.18290)（Direct Preference Optimization）等方法就不单独训练奖励模型，而是直接用回答的比较数据优化语言模型。

与训练时不同，通常的推理不会更新模型的参数。

## 5. 运用 LLM 的周边技术

LLM 能生成自然的文本，但内容不一定符合事实。模型生成看似可信却与事实不符的内容，这一现象称为幻觉（Hallucination）。此外，LLM 仅凭自身无法获取最新信息或公司内部资料，也无法发送邮件。

在实际的应用开发中，LLM 与各种技术组合使用，以弥补这些限制。

### 5.1 Prompt 和 Context

Prompt（提示词）是提供给 LLM 的指令、问题等输入。同一个模型的回答，也会随指令的内容和所提供的信息而变化。

例如，只给出「请总结这段文字」的指令，与给出「请把以下文字总结在 100 字以内，让没有专业知识的读者也能看懂」的指令，输出的长度和表达都会不同。为得到符合目的的输出而设计 Prompt，称为 Prompt Engineering。

Context（上下文）指模型生成回答时使用的上下文信息。Prompt 也是其中的一部分，此外还包括过去的对话记录、参考资料、从外部工具获取的信息等。

模型一次能处理的上下文范围称为 Context Window（上下文窗口）。其大小以 Token 数计，因此还需要根据上限筛选必要的信息。

### 5.2 RAG（Retrieval-Augmented Generation）

假设要开发一个聊天机器人，用于回答有关公司内部公司规章制度的问题。一般的 LLM 不一定学过这家公司特有的公司规章制度。

RAG（检索增强生成）从外部的数据库或文档中检索与用户问题相关的信息，再把检索到的内容交给 LLM 生成回答。

以「带薪休假需要提前几天申请？」这一问题为例，处理步骤如下。

1. 从公司的公司规章制度中检索与带薪休假申请有关的内容。
2. 把检索结果和用户的问题交给 LLM。
3. LLM 根据公司规章制度的内容生成回答。

RAG 无需更新模型参数就能利用外部信息，因此适合需要处理公司内部文档或频繁更新的信息的应用。但即使检索结果合适，模型仍有可能生成错误的回答。

### 5.3 Tool Calling 和 MCP

即使给出「把会议定在明天下午 2 点」的指令，如果没有操作日历的手段，也无法真正登记日程。

Tool Calling（工具调用）是让 LLM 与外部功能协作的方式。应用把可用工具的功能和参数告知模型后，模型就能输出要调用的工具和所需的参数。通常由应用根据这些信息执行实际的操作，再把结果返回给模型。

[MCP](https://modelcontextprotocol.io/)（Model Context Protocol）是 AI 应用连接外部工具和数据源的通用协议。连接方式标准化后，可以减轻为每个外部服务单独实现对接的负担。

Tool Calling 是模型请求使用工具的方式，MCP 是连接应用与外部系统的规范。不使用 MCP 也可以实现 Tool Calling。

### 5.4 AI Agent

基于 LLM 的 AI Agent（智能体）是一类系统，它围绕给定的目标判断需要执行的操作，并根据工具的执行结果决定下一步行动。

例如，收到「请查一下能参加下周会议的时间段，并整理出候选日期」这一请求后，AI Agent 可以按如下方式工作。

1. 从日历获取参会者的日程。
2. 找出所有人都能参加的时间段。
3. 信息不足时，获取更多信息。
4. 整理出候选的日期和时间，提供给用户。

AI Agent 的特点是，不只按预定的顺序执行操作，还能根据中途得到的信息判断下一步做什么。但实际可用的工具和可执行的操作，受应用的设计和权限限制。

## 6. 总结

GPT 这类自回归 LLM 用 Transformer 处理上下文，通过反复预测下一个 Token 生成文本。模型通过预训练获得基础能力，再通过后训练调整对指令的回答等行为。

开发基于 LLM 的应用时，除模型本身的性能外，还要考虑向模型提供哪些信息、与哪些外部功能组合。理解模型的原理和局限，也有助于按目的选用 RAG、Tool Calling 等技术。

---

下一篇：[什么是 Token：工作原理、API 计费与成本优化](02-token.md)
