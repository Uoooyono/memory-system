# Memory System

> 从 VCPToolBox 浪潮算法提取的独立长期记忆知识库系统，为 PI Coding Agent 提供语义驱动的 RAG 记忆能力。

**状态**: 架构设计阶段 | **目标**: PI 生态独立 npm 包

---

## 概述

Memory System 是一个独立的长期记忆检索增强生成（RAG）系统，核心能力：

- **语义向量检索**: HNSW 高性能向量索引
- **浪潮算法增强**: EPA 语义空间定位 + 残差金字塔分解 + LIF 脉冲扩散
- **多源数据摄入**: 文件、对话记录、API 数据统一向量化
- **PI 原生集成**: 通过扩展钩子与 PI Agent 无缝协作

## 架构

```
┌─────────────┐     ┌──────────────────┐     ┌─────────────────┐
│  PI Agent   │────▶│  PI Extension    │────▶│  Memory System  │
│  (消费者)    │     │  (memory-bridge) │     │  (独立 npm 包)   │
└─────────────┘     └──────────────────┘     └─────────────────┘
```

详见 [docs/architecture.md](docs/architecture.md)

## 快速开始

```bash
# 安装
npm install @yourname/memory-core

# 基础使用
import { MemorySystem } from '@yourname/memory-core';

const memory = new MemorySystem({
  apiKey: process.env.EMBEDDING_API_KEY,
  apiUrl: process.env.EMBEDDING_API_URL,
  storePath: './memory-data',
});

await memory.initialize();

// 摄入文档
await memory.ingestFile('./docs/architecture.md', { tags: ['architecture', 'design'] });

// 检索
const results = await memory.search('语义向量检索的实现方式', { k: 5 });
```

## 文档索引

| 文档 | 说明 |
|------|------|
| [AGENTS.md](AGENTS.md) | Agent 交接文档（新 Agent 从这里开始） |
| [docs/architecture.md](docs/architecture.md) | 系统架构设计 |
| [docs/quickstart.md](docs/quickstart.md) | 开发环境搭建 |
| [docs/roadmap.md](docs/roadmap.md) | 开发路线图与进度 |
| [docs/quality-control.md](docs/quality-control.md) | 质量控制规范 |
| [docs/dev-guidelines.md](docs/dev-guidelines.md) | 开发指南 |
| [docs/git-strategy.md](docs/git-strategy.md) | Git 管理策略 |
| [docs/adr/](docs/adr/) | 架构决策记录 |
| [docs/analysis/](docs/analysis/) | 分析报告 |
| [CHANGELOG.md](CHANGELOG.md) | 变更日志 |

## 技术栈

| 组件 | 技术 |
|------|------|
| 向量索引 | Rust N-API (USearch/Vexus) |
| 持久化 | SQLite (better-sqlite3) |
| Embedding | 兼容 OpenAI API 格式 |
| 运行时 | Node.js ≥ 18 / TypeScript |

## 许可证

待定
