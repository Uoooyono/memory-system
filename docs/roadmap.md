# 开发路线图与进度

**最后更新**: 2026-05-18

---

## 阶段总览

```
Phase 1 ────► Phase 2 ────► Phase 3 ────► Phase 4
基础核心      浪潮算法      PI深度集成     知识库抽象
[ ]           [ ]           [ ]            [ ]
```

---

## Phase 1: 最小可行记忆核心

**目标**: 可用的基础向量检索 + PI 工具集成  
**周期**: 1-2 周  
**状态**: ⬜ 未开始

### 1.1 项目骨架
- [ ] 创建 npm 包 `@yuye/memory-core`（package.json, tsconfig.json）
- [ ] 配置 vitest 测试框架
- [ ] 配置 ESLint + Prettier
- [ ] 配置 GitHub Actions CI

### 1.2 数据摄入层
- [ ] `TextChunker.ts` — 从 VCP 移植 token 边界切分
- [ ] `Sanitizer.ts` — HTML/Emoji/ToolMarker 净化
- [ ] `EmbeddingClient.ts` — OpenAI 兼容 Embedding API 客户端（批处理 + 429 重试）

### 1.3 存储层
- [ ] `schema.ts` — SQLite DDL：chunks, files, tags, file_tags, embedding_cache
- [ ] `MemoryDatabase.ts` — better-sqlite3 封装（CRUD + 事务）
- [ ] `VectorIndex.ts` — VexusIndex 封装（HNSW 搜索）
- [ ] `EmbeddingCache.ts` — LRU + content hash 缓存

### 1.4 检索层
- [ ] `KNNRetriever.ts` — 基础 KNN 向量检索
- [ ] `MemorySystem.ts` — 主入口类（initialize/ingest/search/getStats）

### 1.5 测试
- [ ] TextChunker 单元测试
- [ ] MemoryDatabase CRUD 测试
- [ ] KNNRetriever 集成测试
- [ ] MemorySystem 端到端测试

### 1.6 验收标准
- [ ] `npm install && npm test` 全部通过
- [ ] 摄入 100 个文档后，检索响应 < 100ms
- [ ] Embedding 缓存命中率 > 80%

---

## Phase 2: 浪潮算法移植

**目标**: 完整 TagMemo 浪潮算法可用  
**周期**: 2-3 周  
**状态**: ⬜ 未开始

### 2.1 EPA 模块
- [ ] `EPAModule.ts` — 加权 PCA + K-Means → 逻辑深度/语义宽度/世界观门控
- [ ] EPA 初始化流程（冷启动退化）
- [ ] EPA project() / computeLogicDepth() / computeSemanticWidth()
- [ ] 单元测试

### 2.2 残差金字塔
- [ ] `ResidualPyramid.ts` — Gram-Schmidt 正交投影 → 残差分解
- [ ] analyze() → 新颖度/覆盖率/残差能量谱
- [ ] 单元测试

### 2.3 标签共现矩阵
- [ ] `CooccurrenceMatrix.ts` — 有向共现拓扑 (V8.2)
- [ ] buildDirectedCooccurrenceMatrix()
- [ ] computeTagPairSimilarities()

### 2.4 TagMemoEngine
- [ ] 7 步执行管线 (EPA → 残差 → 动态参数 → 门控 → LIF → 去重 → 融合)
- [ ] LIF 脉冲扩散 (Spike Propagation)
- [ ] 动态核心加权 (Dynamic Core Boost)
- [ ] 语言置信度门控 (Language Confidence Gating)
- [ ] applyTagBoost() 主入口
- [ ] 集成测试

### 2.5 结果去重器
- [ ] `ResultDeduplicator.ts` — SVD 主题建模 + 残差选择
- [ ] deduplicate() 完整流程
- [ ] 单元测试

### 2.6 测地线重排
- [ ] `GeodesicReranker.ts` — 基于 LIF 距离场重排
- [ ] geodesicRerank() 实现
- [ ] 单元测试

### 2.7 TagMemoRetriever
- [ ] 整合所有增强模块
- [ ] 分级退化策略
- [ ] 集成测试

### 2.8 验收标准
- [ ] 浪潮算法检索精度 > 基础 KNN 30%（人工评估）
- [ ] 冷启动退化行为正确
- [ ] LIF 脉冲扩散涌现节点数合理（< 50）
- [ ] 检索延迟 < 500ms（完整浪潮管线）

---

## Phase 3: PI 深度集成

**目标**: PI Extension 完整集成  
**周期**: 1-2 周  
**状态**: ⬜ 未开始

### 3.1 memory-bridge Extension
- [ ] `context-hook.ts` — 每轮注入相关记忆
- [ ] `compaction-hook.ts` — EPA 智能压缩
- [ ] `auto-ingest.ts` — 自动摄入对话产物
- [ ] `system-prompt.ts` — 记忆系统使用引导注入

### 3.2 Custom Tools
- [ ] `search_memory` — Agent 主动检索
- [ ] `write_memory` — Agent 主动写入
- [ ] `list_memories` — 浏览记忆库
- [ ] `memory_stats` — 查看状态

### 3.3 命令
- [ ] `/memory:stats` — 显示记忆系统统计
- [ ] `/memory:index` — 手动触发索引

### 3.4 配置
- [ ] `.pi/settings.json` 集成（memory system 配置项）
- [ ] 环境变量说明

### 3.5 验收标准
- [ ] PI 对话中检索记忆无感知延迟
- [ ] 自动摄入不阻塞 Agent 循环
- [ ] EPA 智能压缩减少无效摘要
- [ ] 记忆注入不干扰当前对话主题

---

## Phase 4: 抽象知识库层

**目标**: 多格式统一摄入，知识图谱  
**周期**: 长期演进  
**状态**: ⬜ 未开始

### 4.1 格式适配器
- [ ] `MarkdownAdapter` — .md 结构化解析
- [ ] `CodeAdapter` — 代码语义分段
- [ ] `PDFAdapter` — PDF 文本提取
- [ ] `ImageAdapter` — 多模态 vision embedding

### 4.2 智能分类
- [ ] `AutoTagger` — LLM 驱动自动打标
- [ ] `CategoryClassifier` — 内容自动分类

### 4.3 知识图谱
- [ ] `KnowledgeGraph` — 基于 Tag 共现的图谱构建
- [ ] 图谱查询接口

### 4.4 验收标准
- [ ] 支持 .md/.txt/.pdf/.png 四种格式
- [ ] 自动打标准确率 > 80%
- [ ] 知识图谱可视化

---

## 进度跟踪图例

| 符号 | 含义 |
|------|------|
| ⬜ | 未开始 |
| 🔄 | 进行中 |
| ✅ | 已完成 |
| ❌ | 已取消 |
| ⚠️ | 阻塞中 |

---

## 最近更新

| 日期 | 更新 |
|------|------|
| 2026-05-18 | 项目初始化，架构设计完成，路线图制定 |
