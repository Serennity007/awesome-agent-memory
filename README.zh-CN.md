# Awesome Agent Memory

[English](README.md) | [简体中文](README.zh-CN.md)

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re) ![License: MIT](https://img.shields.io/badge/license-MIT-green.svg) ![Validate](https://github.com/Serennity007/awesome-agent-memory/actions/workflows/validate.yml/badge.svg)

> 给 LLM Agent 的记忆层、知识图谱、基准与论文实用地图。

Agent 缺的往往不是更长的提示词，而是一套能决定记住什么、检索什么、何时更新、何时遗忘的机制。这份清单梳理把这些决策显式化的开源项目与研究。

面向正在选记忆后端的工程师，以及需要基线的研究者。Star 数只是 2026-12-26 的热度快照，不代表质量；收录标准是公开可访问、与 Agent 记忆直接相关、可作为动手起点。

**快照日期 2026-12-26** · **33 个条目** · **4 个分节** · **25 个 GitHub 仓库**

## 按约束选型

| 你需要什么 | 从这里开始 |
| --- | --- |
| 给聊天或 Agent 应用快速加一层记忆 | [Mem0](https://github.com/mem0ai/mem0) |
| 带可自编辑记忆的有状态 Agent 运行时 | [Letta](https://github.com/letta-ai/letta) |
| 带时间变化的事实与关系 | [Graphiti](https://github.com/getzep/graphiti) |
| 本地优先、让 AI 读写 Markdown 笔记 | [Basic Memory](https://github.com/basicmachines-co/basic-memory) |
| 研究可自组织记忆的基线 | [A-Mem](https://github.com/agiresearch/A-mem) |
| 评估助手的长期记忆 | [LongMemEval](https://github.com/xiaowu0162/LongMemEval) |

## AI Builder 系列

本清单是 AI Builder 十三个合集之一，从本地运行、协议、技能、Harness 与生成式界面，到创作生产、推理、记忆、上下文、评测、合成数据、时间序列与自主科研，覆盖构建 AI 系统的主要层：

| 合集 | 关注点 |
| --- | --- |
| [Agent 记忆](https://github.com/Serennity007/awesome-agent-memory) | 记忆层、时序图谱、基准与论文 |
| [Agent 评测](https://github.com/Serennity007/awesome-agent-evals) | Agent 基准、评测框架与可观测性工具 |
| [本地 AI](https://github.com/Serennity007/awesome-local-ai) | 推理运行时、桌面应用、端侧部署与本地微调 |
| [LLM 推理](https://github.com/Serennity007/awesome-llm-reasoning) | 开源推理模型、RLVR 后训练、推理时计算与基准 |
| [AI 科学家](https://github.com/Serennity007/awesome-ai-scientists) | 自主科研系统、深度研究与科研 Agent |
| [合成数据](https://github.com/Serennity007/awesome-synthetic-data) | 数据生成、治理、开放数据集与表格/医疗模拟 |
| [Agent 协议](https://github.com/Serennity007/awesome-agent-protocols) | MCP、A2A、ACP、AG-UI、AP2 规范、SDK 与框架 |
| [时间序列基础模型](https://github.com/Serennity007/awesome-time-series-foundation-models) | 预训练预测模型、概率基线、工具库与基准 |
| [Agent Skills](https://github.com/Serennity007/awesome-agent-skill-packs) | 工程、设计、科研、安全与知识工作的 SKILL.md 技能包 |
| [Agent Harness](https://github.com/Serennity007/awesome-agent-harnesses) | 编码 Agent 运行时、集群、远程控制、护栏与 DeepSeek Harness 生态 |
| [上下文工程](https://github.com/Serennity007/awesome-context-engineering) | token 压缩、持久上下文、代码库图谱、检索与规格驱动工作流 |
| [生成式 UI](https://github.com/Serennity007/awesome-generative-ui) | Agent 前端、生成式 UI 协议、设计工程组件与 AI 设计工作台 |
| [AI 创作生产](https://github.com/Serennity007/awesome-ai-creative-production) | Agent 视频流水线、代码驱动影视工艺、生成式视频/音频模型与创作运行时 |

## 目录

- [记忆层与框架](#记忆层与框架)
- [检索底座](#检索底座)
- [基准与评测](#基准与评测)
- [基础论文](#基础论文)
- [收录原则](#收录原则)

## 记忆层与框架

负责记忆全生命周期（抽取、存储、更新、检索）的项目，可直接接入应用或 Agent。

| 项目 | 它解决什么 | Stars |
| --- | --- | ---: |
| [Mem0](https://github.com/mem0ai/mem0) | 从对话中抽取显著事实供后续检索的记忆层；支持托管与自部署，提供向量和 graph 记忆变体。 | 71.0k |
| [Letta](https://github.com/letta-ai/letta) | MemGPT 一脉的有状态 Agent 平台：可编辑记忆块、归档记忆，以及由工具驱动的自编辑。 | 25.8k |
| [Graphiti](https://github.com/getzep/graphiti) | 面向 Agent 记忆的实时时序知识图谱；同时记录事实何时为真、何时被学到。 | 33.9k |
| [Cognee](https://github.com/topoteretes/cognee) | 把数据写入图与向量存储、再通过简洁 API 向 Agent 提供上下文的记忆引擎。 | 34.2k |
| [MemOS](https://github.com/MemTensor/MemOS) | 面向 LLM 与 Agent 应用的记忆操作系统，提供分层记忆、混合检索和跨任务技能复用。 | 12.7k |
| [MemoryOS (BAI-LAB)](https://github.com/BAI-LAB/MemoryOS) | 面向个性化 Agent 的研究型记忆 OS；组织短、中、长期记忆，并随时间维护用户画像。 | 1.6k |
| [A-Mem](https://github.com/agiresearch/A-mem) | 将交互写成结构化笔记、连接相关笔记并让记忆网络持续演化的 Agentic Memory。 | 1.2k |
| [Basic Memory](https://github.com/basicmachines-co/basic-memory) | 基于纯 Markdown 笔记与知识图谱的本地优先记忆，面向 Claude、Cursor 等工具里的 AI 对话。 | 5.1k |
| [Supermemory](https://github.com/supermemoryai/supermemory) | 提供托管 API 与可自部署组件的记忆及上下文引擎，向 Agent 暴露记忆图谱和检索能力。 | 32.3k |
| [Memobase](https://github.com/memodb-io/memobase) | 面向聊天机器人的画像式长期记忆服务：存储用户属性与情景记忆，并注入提示词。 | 3.0k |
| [Memary](https://github.com/kingjulio8238/Memary) | 面向自主 Agent 的开源记忆层，把交互写入知识图谱并检索相关上下文。 | 2.7k |
| [LangMem](https://github.com/langchain-ai/langmem) | 面向 LangGraph Agent 的记忆原语，包含热路径记忆工具和后台抽取、更新记忆的管理器。 | 1.8k |
| [Motorhead](https://github.com/getmetal/motorhead) | 面向 LLM 应用的记忆与信息检索服务器；独立记忆服务赛道的早期轻量项目。 | 916 |
| [Redis Agent Memory Server](https://github.com/redis/agent-memory-server) | 基于 Redis 的工作记忆与长期记忆服务，支持向量检索、可配置抽取，提供 REST 与 MCP 接口。 | 331 |
| [memsearch](https://github.com/zilliztech/memsearch) | 面向 Claude Code、Codex 等编码 Agent 的持久记忆层，以 Markdown 存储并用 Milvus 建索引。 | 3.1k |
| [Hindsight](https://github.com/hindsightai/hindsight) | 从经验中学习并组织已保留知识的 Agent 记忆系统，让 Agent 能跨任务改进。 | 76.5k |
| [Memori](https://github.com/MemoriLabs/Memori) | 模型无关的记忆基础设施，把 Agent 执行过程与对话转为结构化、持久化的生产状态。 | 19.0k |
| [OpenMemory](https://github.com/mem0ai/openmemory) | 在 Claude Code、Codex、OpenCode 等编码 Agent 之间迁移会话与记忆的 CLI 和 TUI。 | 116 |

## 检索底座

本身不是完整记忆产品，但可作为长期知识访问的强力气合与图谱检索底座。

| 项目 | 它解决什么 | Stars |
| --- | --- | ---: |
| [HippoRAG](https://github.com/OSU-NLP-Group/HippoRAG) | 受海马体索引启发的 LLM 长期记忆：构建知识图谱并用 Personalized PageRank 检索。 | 4.2k |
| [Microsoft GraphRAG](https://github.com/microsoft/graphrag) | 模块化图 RAG：从语料抽取实体和关系，并构建社区摘要。 | 37.4k |
| [LightRAG](https://github.com/HKUDS/LightRAG) | 带实体与关系抽取的图增强检索框架；需要轻量长期检索时的实用底座。 | 41.3k |

## 基准与评测

用它们评估多会话后的召回、时序推理、知识更新和拒答，而不只是单次检索命中。

| 项目 | 它解决什么 | Stars |
| --- | --- | ---: |
| [LoCoMo](https://github.com/snap-research/locomo) | 通过多会话对话与问答评估 LLM Agent 的超长期对话记忆。 | 1.3k |
| [LongMemEval](https://github.com/xiaowu0162/LongMemEval) | ICLR 2025 的聊天助手长期交互记忆基准，覆盖信息抽取、多会话推理、时序推理、知识更新与拒答。 | 1.3k |
| [MemoryAgentBench](https://github.com/HUST-AI-HYZ/MemoryAgentBench) | 通过增量式多轮交互评估 LLM Agent 记忆，而非静态一次性文档检索。 | 501 |
| [Agent Memory Benchmark (Hindsight)](https://github.com/hindsightai/agent-memory-benchmark) | 比较不同 Agent 记忆系统保持与召回能力的开放基准；引用排名前先读任务设计与评分代码。 | 184 |

## 基础论文

设计记忆策略前先读这些。链接指向 arXiv 摘要页，标题沿用作者原文。

| 项目 | 它解决什么 | Stars |
| --- | --- | ---: |
| [MemGPT: Towards LLMs as Operating Systems](https://arxiv.org/abs/2310.08560) | 把 LLM 上下文窗口视为可管理内存，在主上下文与外部存储间换页；Letta 的思想源头。 | — |
| [MemoryBank: Enhancing Large Language Models with Long-Term Memory](https://arxiv.org/abs/2305.10250) | 早期 LLM 伙伴长期记忆设计，引入艾宾浩斯式遗忘与记忆更新。 | — |
| [HippoRAG: Neurobiologically Inspired Long-Term Memory for Large Language Models](https://arxiv.org/abs/2405.14831) | 把图索引与个性化 PageRank 结合，模拟海马体记忆巩固以支持多跳检索。 | — |
| [A-MEM: Agentic Memory for LLM Agents](https://arxiv.org/abs/2502.12110) | 动态记忆网络：每条笔记携带上下文、关键词和标签，并可后续重组链接。 | — |
| [Zep: A Temporal Knowledge Graph Architecture for Agent Memory](https://arxiv.org/abs/2501.13956) | 时序感知的知识图谱记忆架构，区分事件发生时间与写入时间。 | — |
| [Mem0: Building Production-Ready AI Agents with Scalable Long-Term Memory](https://arxiv.org/abs/2504.19413) | 带图变体的抽取—更新式记忆架构，报告了准确率、token 与延迟的权衡。 | — |
| [LongMemEval: Benchmarking Chat Assistants on Long-Term Interactive Memory](https://arxiv.org/abs/2410.10813) | 面向聊天助手的五项长期记忆能力基准与分析，交互历史很长。 | — |
| [Evaluating Very Long-Term Conversational Memory of LLM Agents (LoCoMo)](https://arxiv.org/abs/2402.17753) | 提出超长对话基准，评估带记忆增强的 Agent 在多会话问答与推理上的表现。 | — |

## 收录原则

- 记忆不是换个名字的 RAG：重点看写入策略、整合、冲突处理和遗忘机制。
- 优先选能直接检查已存状态的系统；不可审计的记忆层是负债。
- 用多会话基准评估（LoCoMo、LongMemEval、MemoryAgentBench）；单轮检索分看不到更新与拒答能力。
- 采用托管服务前先核对许可证、部署模式和数据的落点。

## 参与贡献

每个 PR 只加一个项目。给出规范仓库地址、一句说明它具体解决什么记忆问题（不要宣传语），以及它与现有条目相比的差异。

提交前请阅读 [CONTRIBUTING.md](CONTRIBUTING.md)，并运行 `python scripts/build.py --check` 与 `python -m unittest discover -s tests -v`。

## License

MIT — see [LICENSE](LICENSE).
