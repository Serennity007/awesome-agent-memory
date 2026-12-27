# Awesome Agent Memory

[English](README.md) | [简体中文](README.zh-CN.md)

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re) ![License: MIT](https://img.shields.io/badge/license-MIT-green.svg) ![Validate](https://github.com/Serennity007/awesome-agent-memory/actions/workflows/validate.yml/badge.svg)

> A practical map of memory layers, knowledge graphs, benchmarks and papers for LLM agents.

Agents do not need a bigger prompt; they need a way to decide what to remember, what to retrieve, what to update and what to forget. This list maps the open-source projects and research that make those decisions explicit.

It is aimed at builders choosing a memory backend and researchers looking for baselines. Star counts are a popularity snapshot, not a quality score; inclusion means the project is public, relevant to agent memory and useful as a starting point.

**Snapshot 2026-12-26** · **33 entries** · **4 sections** · **25 GitHub repositories**

## Pick by constraint

| What you need | Start with |
| --- | --- |
| A drop-in memory layer for a chat or agent app | [Mem0](https://github.com/mem0ai/mem0) |
| A stateful agent runtime with self-editing memory | [Letta](https://github.com/letta-ai/letta) |
| Temporal facts and changing relationships | [Graphiti](https://github.com/getzep/graphiti) |
| Local-first Markdown notes shared with an AI coding tool | [Basic Memory](https://github.com/basicmachines-co/basic-memory) |
| A research baseline for self-organizing memory | [A-Mem](https://github.com/agiresearch/A-mem) |
| A benchmark for long-term assistant memory | [LongMemEval](https://github.com/xiaowu0162/LongMemEval) |

## The AI Builder series

This list is one of thirteen AI Builder collections, covering the layers of building AI systems from local runtimes, skills, harnesses and generative interfaces to creative production, memory, evaluation, time series and autonomous research:

| Collection | Focus |
| --- | --- |
| [Agent Memory](https://github.com/Serennity007/awesome-agent-memory) | Memory layers, temporal graphs, benchmarks and papers |
| [Agent Evals](https://github.com/Serennity007/awesome-agent-evals) | Agent benchmarks, evaluation frameworks and observability |
| [Local AI](https://github.com/Serennity007/awesome-local-ai) | Inference runtimes, desktop apps, on-device deployment and local tuning |
| [LLM Reasoning](https://github.com/Serennity007/awesome-llm-reasoning) | Open reasoning models, RLVR, inference-time compute and benchmarks |
| [AI Scientists](https://github.com/Serennity007/awesome-ai-scientists) | Autonomous research systems, deep research and scientific agents |
| [Synthetic Data](https://github.com/Serennity007/awesome-synthetic-data) | Generation, curation, open datasets and tabular/health simulation |
| [Agent Protocols](https://github.com/Serennity007/awesome-agent-protocols) | MCP, A2A, ACP, AG-UI, AP2 specifications, SDKs and frameworks |
| [Time Series Foundation Models](https://github.com/Serennity007/awesome-time-series-foundation-models) | Pretrained forecasters, probabilistic baselines, libraries and benchmarks |
| [Agent Skills](https://github.com/Serennity007/awesome-agent-skill-packs) | SKILL.md packs for engineering, design, research, security and knowledge work |
| [Agent Harnesses](https://github.com/Serennity007/awesome-agent-harnesses) | Coding-agent runtimes, fleets, remote control, guardrails and DeepSeek Harness ecosystem |
| [Context Engineering](https://github.com/Serennity007/awesome-context-engineering) | Token compression, persistent context, codebase graphs, retrieval and spec-driven workflows |
| [Generative UI](https://github.com/Serennity007/awesome-generative-ui) | Agent frontends, generative UI protocols, design-engineering components and AI design workspaces |
| [AI Creative Production](https://github.com/Serennity007/awesome-ai-creative-production) | Agentic video pipelines, code-driven film craft, generative video/audio models and creative runtimes |

## Contents

- [Memory layers and frameworks](#memory-layers-and-frameworks)
- [Retrieval substrates](#retrieval-substrates)
- [Benchmarks](#benchmarks)
- [Foundational papers](#foundational-papers)
- [Curation notes](#curation-notes)

## Memory layers and frameworks

Projects that own the memory lifecycle — extraction, storage, update and retrieval — and can be dropped into an application or agent.

| Project | What it gives you | Stars |
| --- | --- | ---: |
| [Mem0](https://github.com/mem0ai/mem0) | Memory layer that extracts salient facts from conversations and retrieves them later; supports managed and self-hosted deployments, with vector and graph memory variants. | 71.0k |
| [Letta](https://github.com/letta-ai/letta) | Stateful-agent platform in the MemGPT lineage: editable memory blocks, archival memory and tool-driven self-editing. | 25.8k |
| [Graphiti](https://github.com/getzep/graphiti) | Real-time temporal knowledge graph for agent memory; tracks when facts were true as well as when they were learned. | 33.9k |
| [Cognee](https://github.com/topoteretes/cognee) | Memory engine that ingests data into a graph plus vector store, then serves context to agents through a compact API. | 34.2k |
| [MemOS](https://github.com/MemTensor/MemOS) | Memory operating system for LLM and agent applications with hierarchical memory, hybrid retrieval and cross-task skill reuse. | 12.7k |
| [MemoryOS (BAI-LAB)](https://github.com/BAI-LAB/MemoryOS) | Research memory OS for personalized agents; organizes short-, mid- and long-term memory and updates a user profile over time. | 1.6k |
| [A-Mem](https://github.com/agiresearch/A-mem) | Agentic memory that turns interactions into structured notes, links related notes and lets the memory network evolve. | 1.2k |
| [Basic Memory](https://github.com/basicmachines-co/basic-memory) | Local-first memory built on plain Markdown notes plus a knowledge graph, designed for AI conversations in tools such as Claude and Cursor. | 5.1k |
| [Supermemory](https://github.com/supermemoryai/supermemory) | Memory and context engine with a hosted API and self-hostable components; exposes memory graph and retrieval to agents. | 32.3k |
| [Memobase](https://github.com/memodb-io/memobase) | Profile-based long-term memory service for chatbots: stores user attributes and episodic memories and injects them into prompts. | 3.0k |
| [Memary](https://github.com/kingjulio8238/Memary) | Open-source memory layer for autonomous agents that stores interactions in a knowledge graph and retrieves relevant context. | 2.7k |
| [LangMem](https://github.com/langchain-ai/langmem) | Memory primitives for LangGraph agents, including hot-path memory tools and background memory managers that extract and update memories. | 1.8k |
| [Motorhead](https://github.com/getmetal/motorhead) | Memory and information-retrieval server for LLM applications; a compact early entrant in the standalone memory-service category. | 916 |
| [Redis Agent Memory Server](https://github.com/redis/agent-memory-server) | Redis-backed working and long-term memory service with vector search, configurable extraction and both REST and MCP interfaces. | 331 |
| [memsearch](https://github.com/zilliztech/memsearch) | Persistent memory layer for coding agents such as Claude Code and Codex, stored as Markdown and indexed with Milvus. | 3.1k |
| [Hindsight](https://github.com/hindsightai/hindsight) | Agent memory system that learns from experience and organizes retained knowledge so agents improve across tasks. | 76.5k |
| [Memori](https://github.com/MemoriLabs/Memori) | LLM-agnostic memory infrastructure that turns agent execution and conversations into structured, persistent state for production systems. | 19.0k |
| [OpenMemory](https://github.com/mem0ai/openmemory) | CLI and TUI for carrying local coding-agent sessions and memory across tools such as Claude Code, Codex and OpenCode. | 116 |

## Retrieval substrates

Graph and retrieval engines that are not full memory products by themselves, but are strong building blocks for long-term knowledge access.

| Project | What it gives you | Stars |
| --- | --- | ---: |
| [HippoRAG](https://github.com/OSU-NLP-Group/HippoRAG) | Long-term memory for LLMs inspired by hippocampal indexing: builds a knowledge graph and retrieves with Personalized PageRank. | 4.2k |
| [Microsoft GraphRAG](https://github.com/microsoft/graphrag) | Modular graph-based RAG that extracts entities and relationships and builds community summaries over a corpus. | 37.4k |
| [LightRAG](https://github.com/HKUDS/LightRAG) | Graph-enhanced retrieval framework with entity and relation extraction; a practical substrate when you need lightweight long-term retrieval. | 41.3k |

## Benchmarks

Use these to measure recall, temporal reasoning, knowledge updates and refusal to answer after many sessions, not just one retrieval hop.

| Project | What it gives you | Stars |
| --- | --- | ---: |
| [LoCoMo](https://github.com/snap-research/locomo) | Evaluating very long-term conversational memory of LLM agents through multi-session dialogue and question answering. | 1.3k |
| [LongMemEval](https://github.com/xiaowu0162/LongMemEval) | ICLR 2025 benchmark for long-term interactive memory in chat assistants, covering extraction, multi-session reasoning, temporal reasoning, updates and abstention. | 1.3k |
| [MemoryAgentBench](https://github.com/HUST-AI-HYZ/MemoryAgentBench) | Evaluates memory in LLM agents through incremental multi-turn interactions rather than static one-shot document retrieval. | 501 |
| [Agent Memory Benchmark (Hindsight)](https://github.com/hindsightai/agent-memory-benchmark) | Open benchmark for comparing agent-memory systems on retention and recall tasks; inspect task design and scoring code before citing rankings. | 184 |

## Foundational papers

Read these before inventing a memory policy. Links point to arXiv abstract pages; citations follow the authors’ titles.

| Project | What it gives you | Stars |
| --- | --- | ---: |
| [MemGPT: Towards LLMs as Operating Systems](https://arxiv.org/abs/2310.08560) | Frames the LLM context window as managed memory with paging between main context and external storage; foundation for Letta. | — |
| [MemoryBank: Enhancing Large Language Models with Long-Term Memory](https://arxiv.org/abs/2305.10250) | Early long-term memory design for LLM companions with Ebbinghaus-style forgetting and memory updating. | — |
| [HippoRAG: Neurobiologically Inspired Long-Term Memory for Large Language Models](https://arxiv.org/abs/2405.14831) | Connects graph indexing with personalized PageRank to emulate hippocampal memory consolidation for multi-hop retrieval. | — |
| [A-MEM: Agentic Memory for LLM Agents](https://arxiv.org/abs/2502.12110) | Dynamic memory network whose notes carry context, keywords and tags, and form links that can be reorganized later. | — |
| [Zep: A Temporal Knowledge Graph Architecture for Agent Memory](https://arxiv.org/abs/2501.13956) | Temporally aware knowledge-graph memory architecture that separates event time from ingestion time. | — |
| [Mem0: Building Production-Ready AI Agents with Scalable Long-Term Memory](https://arxiv.org/abs/2504.19413) | Extraction-and-update memory architecture with graph variant; reports accuracy, token and latency trade-offs. | — |
| [LongMemEval: Benchmarking Chat Assistants on Long-Term Interactive Memory](https://arxiv.org/abs/2410.10813) | Benchmark and analysis of five core long-term memory abilities for chat assistants across long interaction histories. | — |
| [Evaluating Very Long-Term Conversational Memory of LLM Agents (LoCoMo)](https://arxiv.org/abs/2402.17753) | Introduces a long-conversation benchmark and evaluates memory-augmented agents on multi-session QA and reasoning. | — |

## Curation notes

- Memory is not RAG with a new name: look for write policies, consolidation, conflict handling and forgetting.
- Prefer systems that let you inspect stored state. A memory layer you cannot audit is a liability.
- Evaluate on multi-session workloads (LoCoMo, LongMemEval, MemoryAgentBench); single-turn retrieval scores miss updates and abstention.
- Check the license, deployment model and data gravity before adopting a managed service.

## Contributing

Open a PR with one project per change. Add the canonical repository URL, a one-sentence description of what it does for memory (not marketing copy), and why it is distinct from an entry already here.

Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a PR, then run `python scripts/build.py --check` and `python -m unittest discover -s tests -v`.

## License

MIT — see [LICENSE](LICENSE).
