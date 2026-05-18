# AGENTS.md — Memory System 项目交接文档

> **目标读者**: 接手本项目的新 AI Agent 或开发者  
> **阅读时间**: ~10 分钟  
> **最后更新**: 2026-05-18

---

## 1. 项目一句话概述

从 VCPToolBox 提取浪潮算法（TagMemo Wave Algorithm），构建独立长期记忆知识库系统，作为 npm 包供 PI Coding Agent 使用。

## 2. 项目当前状态

- **阶段**: 架构设计完成，Phase 1 待开工
- **代码**: 尚未开始编写（仅有分析文档和架构设计）
- **依赖**: 需研究 VCPToolBox 源码（`/Users/yuye/AILearning/VCPToolBox/`）
- **参考实现**: VCP 的 KnowledgeBaseManager.js、TagMemoEngine.js、EPAModule.js 等

## 3. 关键文件地图

```
memory-system/
├── README.md                              ← 项目门面
├── AGENTS.md                              ← 你正在读的文件
├── CHANGELOG.md                           ← 变更日志
├── .gitignore
├── docs/
│   ├── architecture.md                    ← 系统架构设计（必读）
│   ├── quickstart.md                      ← 开发环境搭建
│   ├── roadmap.md                         ← 路线图与进度
│   ├── quality-control.md                 ← 质量控制
│   ├── dev-guidelines.md                  ← 开发指南
│   ├── git-strategy.md                    ← Git 策略
│   ├── adr/                               ← 架构决策记录
│   │   ├── README.md
│   │   └── 001-memory-system-as-standalone-package.md
│   └── analysis/
│       └── 2026-05-18-vcp-pi-context-analysis.md  ← 原始分析（必读）
└── src/                                   ← 待创建（Phase 1）
```

## 4. 架构核心决策（必须理解）

### 决策 1：独立包，非 PI 内嵌
Memory System 是独立 npm 包，通过 PI Extension（薄适配层）与 PI 集成。**不是** PI 的内部模块。

**理由**: 避免污染 PI 核心；记忆系统可独立演进；可供非 PI 场景使用。

### 决策 2：四层架构
```
Data Ingestion → Storage & Indexing → Retrieval & Enhancement → PI Integration
```

### 决策 3：分级退化策略
TagMemo 浪潮算法依赖大量已标注数据，冷启动时自动退化：
- tags < 100 → 纯 KNN 检索
- 100 ≤ tags < 1000 → KNN + EPA 增强
- tags ≥ 1000 → 完整浪潮算法（EPA + ResidualPyramid + LIF Spike）

## 5. 待办事项（接手后第一件事）

- [ ] 阅读 `docs/analysis/2026-05-18-vcp-pi-context-analysis.md`
- [ ] 阅读 `docs/architecture.md`
- [ ] 搭建开发环境（见 `docs/quickstart.md`）
- [ ] 开始 Phase 1：创建 npm 包骨架 + TextChunker + EmbeddingClient + SQLite Schema
- [ ] 更新 `docs/roadmap.md` 进度

## 6. 关键参考

### VCP 源码（核心算法来源）
| 文件 | 说明 |
|------|------|
| `KnowledgeBaseManager.js` | SQLite Schema、多索引架构、RAG 检索管线 |
| `TagMemoEngine.js` | 浪潮算法核心：7 步管线、LIF 脉冲扩散 |
| `EPAModule.js` | 加权 PCA + K-Means → 逻辑深度/语义宽度 |
| `ResidualPyramid.js` | Gram-Schmidt → 残差分解、新颖度/覆盖率 |
| `ResultDeduplicator.js` | SVD 主题建模 + 残差选择去重 |
| `TextChunker.js` | Token 边界文本切分 |
| `EmbeddingUtils.js` | 批量 Embedding API 调用 |
| `rust-vexus-lite/` | Rust HNSW 向量索引（含预编译 .node） |

### PI 文档（集成目标）
| 文档 | 说明 |
|------|------|
| `docs/compaction.md` | PI Compaction 机制 |
| `docs/extensions.md` | PI 扩展钩子 API（`context`, `session_before_compact` 等） |
| `docs/session-format.md` | Session Tree 格式与 Context Building |

位置: `/opt/homebrew/lib/node_modules/@earendil-works/pi-coding-agent/docs/`

## 7. 沟通约定

- 所有架构决策必须先写 ADR（`docs/adr/`）再实现
- 进度更新在 `docs/roadmap.md` 中记录
- 代码变更在 `CHANGELOG.md` 中记录
- 质量门禁见 `docs/quality-control.md`
