# 系统架构设计

**版本**: 1.0  
**日期**: 2026-05-18  
**状态**: 设计阶段

---

## 1. 架构原则

1. **独立部署**: Memory System 是独立 npm 包，不嵌入 PI 内部
2. **分层解耦**: 摄入/存储/检索/集成 四层各司其职，层间通过接口通信
3. **渐进增强**: 核心功能最小化，浪潮算法作为可选增强模块
4. **退化策略**: 任何高级算法不可用时自动退化到基础实现
5. **PI 集成为薄层**: PI 集成代码是数个子类的 Extension，不侵入记忆系统主体

---

## 2. 四层架构

```
┌──────────────────────────────────────────────────────────────────┐
│                     Layer 4: PI Integration                       │
│  ┌──────────┐  ┌──────────────┐  ┌──────────────┐               │
│  │context   │  │compaction    │  │Custom Tools  │               │
│  │hook      │  │hook          │  │(search/write)│               │
│  └──────────┘  └──────────────┘  └──────────────┘               │
│                                                                   │
│  PI Extension "memory-bridge" — 薄适配层，~300 行代码             │
└────────────────────────────────┬──────────────────────────────────┘
                                 │ public API
┌────────────────────────────────┼──────────────────────────────────┐
│                     Layer 3: Retrieval & Enhancement              │
│  ┌────────────┐ ┌───────────┐ ┌───────────────┐ ┌────────────┐  │
│  │TagMemo     │ │EPA Module │ │ResidualPyramid│ │ResultDedup │  │
│  │Engine      │ │           │ │               │ │            │  │
│  │7步管线+LIF │ │PCA+KMeans │ │Gram-Schmidt   │ │SVD去重     │  │
│  └────────────┘ └───────────┘ └───────────────┘ └────────────┘  │
│  ┌────────────┐ ┌───────────┐                                    │
│  │Geodesic    │ │TimeDecay/ │                                    │
│  │Rerank      │ │RRF Merge  │                                    │
│  └────────────┘ └───────────┘                                    │
│                                                                   │
│  统一接口: MemorySystem.search(query, options) → SearchResult[]   │
└────────────────────────────────┬──────────────────────────────────┘
                                 │
┌────────────────────────────────┼──────────────────────────────────┐
│                     Layer 2: Storage & Indexing                   │
│  ┌────────────┐ ┌──────────────┐ ┌──────────────────────────────┐│
│  │VexusIndex  │ │SQLite Schema │ │Embedding Cache               ││
│  │(HNSW)      │ │chunks,tags,  │ │(LRU + content hash)          ││
│  │            │ │file_tags     │ │                              ││
│  └────────────┘ └──────────────┘ └──────────────────────────────┘│
│  ┌────────────────────┐ ┌──────────────────┐                     │
│  │Tag Cooccurrence    │ │FoldingStore      │                     │
│  │Matrix (V8.2有向)    │ │(可选)            │                     │
│  └────────────────────┘ └──────────────────┘                     │
│                                                                   │
│  统一接口: MemoryDatabase (SQLite), VectorIndex (HNSW)            │
└────────────────────────────────┬──────────────────────────────────┘
                                 │
┌────────────────────────────────┼──────────────────────────────────┐
│                     Layer 1: Data Ingestion                       │
│  ┌────────────┐ ┌──────────────┐ ┌──────────────────────────────┐│
│  │TextChunker │ │Embedding API │ │Sanitizer                     ││
│  │            │ │Client        │ │(HTML/Emoji/ToolMarker净化)   ││
│  └────────────┘ └──────────────┘ └──────────────────────────────┘│
│  ┌────────────┐ ┌──────────────┐ ┌──────────────────────────────┐│
│  │FileWatcher │ │Tag           │ │Format Adapters               ││
│  │(chokidar)  │ │Classifier    │ │(.md/.txt/code/...)           ││
│  └────────────┘ └──────────────┘ └──────────────────────────────┘│
│                                                                   │
│  统一接口: MemorySystem.ingest(content, options) → IngestResult   │
└──────────────────────────────────────────────────────────────────┘
```

---

## 3. 核心接口设计

### 3.1 MemorySystem（主入口）

```typescript
class MemorySystem {
  constructor(config: MemoryConfig);
  
  // 生命周期
  async initialize(): Promise<void>;
  async shutdown(): Promise<void>;
  
  // 数据摄入
  async ingest(content: string, options: IngestOptions): Promise<IngestResult>;
  async ingestFile(filePath: string, options?: IngestOptions): Promise<IngestResult>;
  async ingestBatch(items: IngestItem[]): Promise<IngestResult[]>;
  
  // 检索
  async search(query: string, options?: SearchOptions): Promise<SearchResult[]>;
  
  // 管理
  async getStats(): Promise<MemoryStats>;
  async deleteEntry(id: string): Promise<void>;
  async vacuum(): Promise<void>;
}
```

### 3.2 SearchOptions

```typescript
interface SearchOptions {
  k?: number;                    // 返回结果数 (默认 5)
  strategy?: 'knn' | 'tagmemo' | 'hybrid';  // 检索策略
  scope?: string | string[];     // 搜索范围（日记本名称）
  tagFilter?: string[];          // Tag 过滤
  timeRange?: [Date, Date];      // 时间范围
  useGeodesicRerank?: boolean;   // 测地线重排
  alpha?: number;                // 地线混合权重
  coreTags?: string[];           // 核心标签（特权保留）
  coreBoostFactor?: number;      // 核心标签权重因子
}
```

### 3.3 IngestOptions

```typescript
interface IngestOptions {
  tags?: string[];               // 标签列表
  category?: string;             // 分类: fact|decision|learning|todo
  source?: string;               // 来源: pi-agent|pi-agent-auto|file|api
  metadata?: Record<string, any>;// 自定义元数据
  folder?: string;               // 日记本/文件夹名称
}
```

---

## 4. 数据库 Schema

### 4.1 chunks 表

```sql
CREATE TABLE IF NOT EXISTS chunks (
    id          INTEGER PRIMARY KEY AUTOINCREMENT,
    file_id     INTEGER NOT NULL REFERENCES files(id) ON DELETE CASCADE,
    chunk_index INTEGER NOT NULL,
    content     TEXT NOT NULL,
    vector      BLOB,            -- Float32Array → BLOB
    token_count INTEGER,
    created_at  INTEGER NOT NULL DEFAULT (strftime('%s','now')),
    UNIQUE(file_id, chunk_index)
);
```

### 4.2 files 表

```sql
CREATE TABLE IF NOT EXISTS files (
    id          INTEGER PRIMARY KEY AUTOINCREMENT,
    path        TEXT NOT NULL UNIQUE,
    folder      TEXT NOT NULL DEFAULT 'default',
    filename    TEXT NOT NULL,
    hash        TEXT NOT NULL,    -- SHA-256 of file content
    file_size   INTEGER,
    mime_type   TEXT,
    created_at  INTEGER NOT NULL DEFAULT (strftime('%s','now')),
    updated_at  INTEGER NOT NULL DEFAULT (strftime('%s','now'))
);
```

### 4.3 tags 表

```sql
CREATE TABLE IF NOT EXISTS tags (
    id          INTEGER PRIMARY KEY AUTOINCREMENT,
    name        TEXT NOT NULL UNIQUE,
    vector      BLOB,
    usage_count INTEGER DEFAULT 1,
    created_at  INTEGER NOT NULL DEFAULT (strftime('%s','now'))
);
```

### 4.4 file_tags 关联表

```sql
CREATE TABLE IF NOT EXISTS file_tags (
    file_id     INTEGER NOT NULL REFERENCES files(id) ON DELETE CASCADE,
    tag_id      INTEGER NOT NULL REFERENCES tags(id) ON DELETE CASCADE,
    PRIMARY KEY (file_id, tag_id)
);
```

### 4.5 embedding_cache 表

```sql
CREATE TABLE IF NOT EXISTS embedding_cache (
    text_hash   TEXT PRIMARY KEY,  -- SHA-256 of text
    text_preview TEXT NOT NULL,    -- 前 80 字符
    vector      BLOB NOT NULL,
    model       TEXT NOT NULL,
    dimension   INTEGER NOT NULL,
    created_at  INTEGER NOT NULL
);
```

---

## 5. 检索管线

```
用户查询文本
    │
    ▼
[Sanitizer] 净化 (HTML/Emoji/ToolMarker)
    │
    ▼
[TextChunker] 切分 (如果超过 token 限制)
    │
    ▼
[EmbeddingClient] 向量化
    │
    ├─ strategy=knn ──────────────────────┐
    │                                     ▼
    │                              [VexusIndex.search()]
    │                                     │
    ├─ strategy=tagmemo ──────────────────┤
    │  [EPA.project()] 语义空间定位        │
    │  [ResidualPyramid.analyze()] 残差分解│
    │  [TagMemoEngine.applyTagBoost()] 增强│
    │   ├─ EPA 动态参数计算               │
    │   ├─ 世界观/语言门控                 │
    │   ├─ LIF 脉冲扩散                   │
    │   └─ 语义去重                       │
    │  [VexusIndex.search(boostedVec)]    │
    │                                     │
    └─ strategy=hybrid ───────────────────┤
       BM25 关键词召回 + 向量语义重排      │
                                         │
                                         ▼
                              [geodesicRerank?] 测地线重排
                                         │
                                         ▼
                              [ResultDeduplicator] SVD 去重
                                         │
                                         ▼
                              [TimeDecay] 时间衰减
                                         │
                                         ▼
                              [RRF Merge] 多路结果融合
                                         │
                                         ▼
                              hydrate → 完整 SearchResult[]
```

---

## 6. 退化策略矩阵

| 条件 | 行为 |
|------|------|
| tags < 100 | 纯 KNN，不使用 TagMemo |
| 100 ≤ tags < 1000 | KNN + EPA 增强（无 LIF 脉冲扩散） |
| tags ≥ 1000 | 完整浪潮算法 |
| Embedding API 不可用 | 报错，不退化（必须依赖） |
| VexusIndex 不可用 | 回退纯 JS USearch |
| Tag 共现矩阵为空 | LIF 脉冲静默跳过 |
| EPA 未初始化 | 跳过 EPA，使用默认参数 |

---

## 7. PI 集成层架构

```
PI Extension "memory-bridge"
│
├─ pi.on("context")              → 检索 + 注入记忆到消息列表
├─ pi.on("session_before_compact") → EPA 感知的智能压缩
├─ pi.on("message_end")          → 自动摄入对话产物（异步）
├─ pi.on("before_agent_start")   → 注入记忆系统使用引导到 system prompt
│
├─ pi.registerTool("search_memory")  → Agent 主动检索
├─ pi.registerTool("write_memory")   → Agent 主动写入
├─ pi.registerTool("list_memories")  → Agent 浏览记忆
│
└─ pi.registerCommand("memory:stats") → 查看记忆系统状态
```

---

## 8. 技术选型

| 组件 | 选择 | 理由 |
|------|------|------|
| 语言 | TypeScript | 与 PI 生态一致，类型安全 |
| 向量索引 | Rust Vexus (USearch) | VCP 已验证的高性能方案 |
| 数据库 | better-sqlite3 | 同步 API，零配置，WAL 模式 |
| Embedding | OpenAI 兼容 API | 模型灵活切换 |
| 文件监听 | chokidar | VCP 已验证的稳定方案 |
| 包管理 | npm | PI 生态标准 |
| 测试 | vitest | 与 PI 一致 |

---

## 9. 目录结构（目标）

```
memory-core/
├── package.json
├── tsconfig.json
├── README.md
├── CHANGELOG.md
├── .gitignore
├── src/
│   ├── index.ts                    # MemorySystem 主入口
│   ├── config.ts                   # 配置类型与默认值
│   ├── ingestion/
│   │   ├── index.ts                # IngestionPipeline
│   │   ├── TextChunker.ts          # 文本切分
│   │   ├── Sanitizer.ts            # 内容净化
│   │   ├── FileWatcher.ts          # 文件监听
│   │   └── EmbeddingClient.ts      # Embedding API 客户端
│   ├── storage/
│   │   ├── index.ts                # MemoryDatabase
│   │   ├── schema.ts               # SQLite Schema DDL
│   │   ├── VectorIndex.ts          # VexusIndex 封装
│   │   └── EmbeddingCache.ts       # 向量缓存
│   ├── retrieval/
│   │   ├── index.ts                # Retriever
│   │   ├── KNNRetriever.ts         # 基础 KNN
│   │   ├── TagMemoRetriever.ts     # 浪潮增强检索
│   │   └── HybridRetriever.ts      # BM25+向量混合
│   ├── enhancement/
│   │   ├── EPAModule.ts            # EPA 语义定位
│   │   ├── ResidualPyramid.ts      # 残差金字塔
│   │   ├── TagMemoEngine.ts        # 浪潮算法引擎
│   │   ├── ResultDeduplicator.ts   # 结果去重
│   │   ├── CooccurrenceMatrix.ts   # 标签共现矩阵
│   │   └── GeodesicReranker.ts     # 测地线重排
│   └── utils/
│       ├── vector-utils.ts         # 向量数学工具
│       └── token-counter.ts        # Token 计数
├── native/                         # Rust Vexus 预编译二进制
│   ├── index.js                    # N-API 胶水层
│   ├── index.d.ts                  # TypeScript 类型
│   └── *.node                      # 平台特定二进制
├── test/
│   ├── unit/
│   └── integration/
└── docs/
    └── (文档)
```

---

## 10. 演进路线

```
Phase 1 ────► Phase 2 ────► Phase 3 ────► Phase 4
基础核心      浪潮算法      PI深度集成     知识库抽象层
(1-2周)       (2-3周)       (1-2周)        (长期)
```
