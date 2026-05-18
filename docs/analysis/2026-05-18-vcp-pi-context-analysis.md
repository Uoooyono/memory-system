# VCP 上下文处理迁移到 PI 分析

**日期**: 2026-05-18  
**作者**: yuye  
**状态**: 分析完成，进入架构设计阶段

---

## 1. 背景与目标

将 VCPToolBox 的长期记忆管理算法（浪潮算法、EPA、残差金字塔等）提取为独立的 memory-system，用于处理进入系统的所有数据（Agent 对话产物 + 文件知识库），Pi Agent 在围绕 PI 构建的 RAG 数据库中自由检索所需内容。同时扩展 PI 的上下文处理能力以适配这套 RAG 长期记忆知识库。

---

## 2. VCP 上下文处理模块全景

VCP 的上下文处理分四个层次：

### 2.1 第一层：Token 数量级裁剪
`contextManager.pruneMessages()` — 消息条数过多时从最老开始砍，由客户端传入 `contextTokenLimit` 参数触发。

### 2.2 第二层：系统提示词动态折叠
`resolveDynamicFoldProtocol()` — 在 `messageProcessor.replaceAgentVariables` 中执行。解析 `vcp_dynamic_fold` JSON 协议，将工具描述按**语义相似度**与当前对话上下文比较，只展开相关的描述块，折叠不相关的。

核心机制：余弦相似度匹配 + 阈值阶梯。

### 2.3 第三层：对话正文语义折叠 V2
`ContextFoldingV2` — 折叠远距离、低相关性的 AI 历史回复。用 EPA 指标（逻辑深度 L、语义宽度 S）计算动态阈值：

```
threshold = clamp(0.40 + 0.10*L - 0.10*S, 0.30, 0.50)
```

对每个深层的 assistant 消息计算与当前上下文向量的余弦相似度，低于阈值的替换为 `[VCP上下文语义折叠-本层摘要:xxx]`。

### 2.4 第四层：ContextBridge 向量引力场
暴露给其他插件的只读接口：衰减聚合上下文向量、EPA 指标、语义分段、向量数学工具等。依赖 RAGDiaryPlugin 的向量化管线。

---

## 3. PI 上下文处理设计

### 3.1 Compaction（压缩）
纯 token 计数驱动：当 `contextTokens > contextWindow - reserveTokens`（默认留 16384 token），自动将最老的消息总结为结构化摘要（Goal → Progress → Decisions → Next Steps → Critical Context），保留最近的 ~20K token。

关键钩子：`session_before_compact` — 扩展可取消或自定义压缩逻辑。

### 3.2 Branch Summarization（分支摘要）
`/tree` 切换分支时，对放弃的分支生成摘要注入新分支。

关键钩子：`session_before_tree`

### 3.3 `context` 事件（最关键）
每次 LLM 调用前触发，提供 messages 的深拷贝，扩展可以修改消息数组后返回。

### 3.4 `before_agent_start` 事件
可以注入消息或修改系统提示词。

### 3.5 Session 树形结构
JSONL 格式存储，`buildSessionContext()` 从叶子走到根构建上下文，遇到 `CompactionEntry` 先输出摘要再输出后续消息。

---

## 4. 核心结论：不会本质性干扰

### 4.1 两者不是同一层面的东西

| 维度 | VCP | PI |
|------|-----|----|
| 架构角色 | 代理中间件（在客户端和LLM API之间） | 终端Agent框架（直接管理Agent循环） |
| 上下文修改入口 | HTTP请求拦截 → 消息体预处理管线 | 扩展事件钩子（`context`/`before_agent_start`） |
| 压缩触发条件 | 语义驱动（相似度低于阈值即折叠） | Token驱动（超出窗口余量才压缩） |
| 压缩粒度 | 逐条消息（单个assistant块） | 批量消息（一大段历史整体总结） |
| 存储方式 | SQLite FoldingStore + 向量缓存 | JSONL Session Tree |

### 4.2 互补的分层防御

```
PI 的核心循环：
  buildSessionContext() → [context 事件 → VCP语义折叠] → LLM调用
                                                    ↑
                                          如果 token 仍超标
                                               ↓
                                        PI Compaction
```

VCP 的语义折叠是**预防性**的，PI 的 Compaction 是**兜底性**的。二者是分层防御，不是两个互相覆盖的写入者。

### 4.3 三个注意点

1. **双重压缩风险**（可协调）：VCP 折叠 + PI Compaction 可能先后触发。解法：协调阈值，或让 VCP 折叠输出与 PI CompactionEntry 格式兼容。
2. **Embedding API 额外开销**（非干扰，需注意）：PI 不做 embedding 调用，迁移后每次对话会多出 embedding 成本。
3. **系统提示词管理差异**（需适配）：VCP 用 `{{placeholder}}` 占位符管线，PI 用 `systemPromptOptions` 分散构建。

---

## 5. 架构设计方案

### 5.1 四层分离架构

```
┌─────────────────────────────────────────────────────────┐
│                   PI Agent Harness                       │
│  ┌──────────┐  ┌──────────┐  ┌──────────────────────┐  │
│  │ context  │  │ compact  │  │  Custom Tools         │  │
│  │  event   │  │  event   │  │ (search/recall/write) │  │
│  └────┬─────┘  └────┬─────┘  └──────────┬───────────┘  │
│       │              │                   │               │
│       └──────────────┼───────────────────┘               │
│                      │                                   │
│              ┌───────▼────────┐                          │
│              │  PI Extension  │  ← 薄适配层               │
│              │ (memory-bridge)│                          │
│              └───────┬────────┘                          │
└──────────────────────┼──────────────────────────────────┘
                       │
┌──────────────────────┼──────────────────────────────────┐
│            Memory System (独立 npm 包)                    │
│                      │                                    │
│  ┌───────────────────▼──────────────────────────────┐   │
│  │           Retrieval & Enhancement                 │   │
│  │  TagMemoEngine  │  EPA  │  ResidualPyramid       │   │
│  │  LIF Spike      │  Geodesic Rerank │  PSR        │   │
│  │  ResultDeduplicator(SVD)  │  TimeDecay/RRF       │   │
│  └───────────────────┬──────────────────────────────┘   │
│                      │                                    │
│  ┌───────────────────▼──────────────────────────────┐   │
│  │           Storage & Indexing                      │   │
│  │  SQLite (chunks/tags/file_tags/embeddings)       │   │
│  │  VexusIndex (HNSW)  │  Tag Cooccurrence Matrix   │   │
│  │  Embedding Cache    │  FoldingStore              │   │
│  └───────────────────┬──────────────────────────────┘   │
│                      │                                    │
│  ┌───────────────────▼──────────────────────────────┐   │
│  │           Data Ingestion                          │   │
│  │  TextChunker  │  FileWatcher  │  Embedding API   │   │
│  │  Sanitizer    │  Tag Classifier                   │   │
│  └───────────────────┬──────────────────────────────┘   │
└──────────────────────┼──────────────────────────────────┘
                       │
         ┌─────────────┼─────────────┐
         ▼             ▼             ▼
    [.md/.txt]   [对话记录]    [外部API数据]
    文件知识库    Agent产物      未来扩展
```

### 5.2 VCP 能力迁移清单

**需要迁移的：**

| 模块 | 来源文件 | 作用 | 难度 |
|------|----------|------|------|
| TextChunker | `TextChunker.js` | 按 token 边界切分文本 | 低 |
| EmbeddingUtils | `EmbeddingUtils.js` | 批量 Embedding API 调用 | 低 |
| Sanitizer | `RAGDiaryPlugin` 中提取 | HTML/Emoji/ToolMarker 净化 | 低 |
| SQLite Schema | `KnowledgeBaseManager._initSchema()` | chunks/tags/file_tags 表 | 中 |
| VexusIndex (HNSW) | `rust-vexus-lite/` | 向量最近邻搜索 | 中 |
| Tag Cooccurrence | `TagMemoEngine.buildDirectedCooccurrenceMatrix()` | 标签共现拓扑 | 中 |
| EPAModule | `EPAModule.js` | 加权 PCA + K-Means → L/S/世界观 | 中高 |
| ResidualPyramid | `ResidualPyramid.js` | Gram-Schmidt → 残差分解 | 中高 |
| TagMemoEngine | `TagMemoEngine.js` | 浪潮算法: 7步管线 + LIF | 高 |
| ResultDeduplicator | `ResultDeduplicator.js` | SVD 主题建模 + 去重 | 中 |
| Geodesic Rerank | `TagMemoEngine.geodesicRerank()` | 测地线重排 | 中 |

**不需要迁移的：**

| 模块 | 原因 |
|------|------|
| `messageProcessor.js` | PI 没有 `{{placeholder}}` 管线 |
| `ContextFoldingV2` | PI 有 Compaction + `context` 事件替代 |
| `ContextBridge` | PI ExtensionAPI 已提供跨扩展通信 |
| `chatCompletionHandler.js` | PI 完全不同的 Agent 循环 |
| `server.js` / Express 层 | PI 不是 HTTP 代理 |

### 5.3 PI 集成路径

**路径 1：`context` 事件 — 每轮注入相关记忆（最重要）**
每轮 LLM 调用前检索最相关的长期记忆并注入消息列表。

**路径 2：`session_before_compact` — 记忆感知的智能压缩**
利用 EPA 指标指导 PI Compaction 行为（高逻辑深度时保守压缩）。

**路径 3：Custom Tools — Agent 主动调用记忆**
注册 `search_memory` / `write_memory` 等工具让 Agent 主动检索和写入。

**路径 4：`message_end` — 自动摄入对话产物**
异步将高信息密度的对话内容自动写入长期记忆。

---

## 6. 实施路线图

### Phase 1：最小可行记忆核心（1-2 周）
独立 npm 包，包含 TextChunker、EmbeddingClient、SQLite Schema、基础 KNN 检索。不碰浪潮算法，先跑通 PI 工具集成。

### Phase 2：浪潮算法移植（2-3 周）
EPA → ResidualPyramid → TagMemoEngine → ResultDeduplicator。设计冷启动退化策略：tags<100 → 纯 KNN；100~1000 → EPA only；>1000 → 完整浪潮。

### Phase 3：PI 深度集成（1-2 周）
context-hook / compaction-hook / custom-tools / auto-ingest / system-prompt 注入。

### Phase 4：抽象知识库层（长期演进）
多文件类型适配器（Markdown/Code/PDF/Image）→ 自动打标 → 知识图谱。

---

## 7. 关键风险

| 风险 | 缓解 |
|------|------|
| Rust Vexus 编译/平台兼容 | 预编译 .node 文件 + 回退纯 JS USearch |
| Embedding API 成本 | LRU 缓存 + 内容哈希去重 |
| TagMemo 冷启动 | 分级退化策略 |
| PI 扩展加载性能 | 懒初始化，首次检索才加载索引 |
| PI Compaction 与记忆注入冲突 | `context` 事件在 Compaction 之后执行，记忆注入的新消息不会被误删 |

---

## 参考文献

- VCPToolBox 源码: `/Users/yuye/AILearning/VCPToolBox/`
- PI 文档: `/opt/homebrew/lib/node_modules/@earendil-works/pi-coding-agent/docs/`
  - `compaction.md` — PI Compaction 机制
  - `sessions.md` — Session Tree 结构
  - `session-format.md` — JSONL 格式与 Context Building
  - `extensions.md` — 扩展钩子 API
- VCP 文档:
  - `VCP记忆管理系统.md` — 记忆系统全貌
  - `TagMemo_Wave_Algorithm_Deep_Dive.md` — 浪潮算法详解
  - `docs/CONTEXT_FOLDING_V2_DEVPLAN.md` — 语义折叠设计
  - `docs/CONTEXT_BRIDGE.md` — ContextBridge API
  - `docs/V8_GEODESIC_RERANK_DEVPLAN.md` — 测地线重排
  - `docs/MEMORY_SYSTEM.md` — 记忆系统架构
  - `docs/ARCHITECTURE.md` — VCP 整体架构
