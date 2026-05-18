# 质量控制规范

**版本**: 1.0  
**日期**: 2026-05-18

---

## 1. 质量门禁（Checklist）

每个 Phase 完成前必须通过以下门禁。**所有门禁 FAIL 时不得合并到 main**。

### 1.1 代码质量

| # | 门禁项 | 检查方式 | 责任人 |
|---|--------|----------|--------|
| C1 | TypeScript 编译零错误 | `tsc --noEmit` | 开发者 |
| C2 | ESLint 零错误 | `eslint src/` | CI |
| C3 | 单元测试覆盖率 ≥ 80% | vitest + c8 | CI |
| C4 | 集成测试全部通过 | `npm test` | CI |
| C5 | 无 `console.log` 残留（使用专用 logger） | ESLint rule | CI |

### 1.2 性能

| # | 门禁项 | 检查方式 | 阈值 |
|---|--------|----------|------|
| P1 | 检索延迟 | 集成测试 | < 500ms (KNN), < 1s (TagMemo) |
| P2 | 摄入吞吐 | 集成测试 | > 10 docs/s |
| P3 | Embedding 缓存命中率 | 统计上报 | > 80% |
| P4 | 内存占用 | 集成测试 | < 500MB (10万 chunk) |

### 1.3 设计

| # | 门禁项 | 检查方式 | 责任人 |
|---|--------|----------|--------|
| D1 | 新模块有 ADR | PR 审查 | 开发者 |
| D2 | 公开 API 有 JSDoc 注释 | ESLint rule | 开发者 |
| D3 | 不破坏现有接口（语义化版本） | PR 审查 | Reviewer |
| D4 | 依赖最小化（新增依赖需评审） | PR 审查 | Reviewer |

### 1.4 退化策略

| # | 门禁项 | 检查方式 |
|---|--------|----------|
| F1 | 冷启动（tags=0）可用 | 集成测试 |
| F2 | Embedding API 故障时优雅报错 | 集成测试 |
| F3 | SQLite 损坏时自动修复 | 集成测试（模拟磁盘故障） |

---

## 2. 测试策略

### 2.1 测试金字塔

```
        ┌──────┐
        │ E2E  │  ~5%: 完整 PI 集成场景
        ├──────┤
        │ 集成  │  ~20%: 模块间交互
        ├──────┤
        │ 单元  │  ~75%: 纯函数/类方法
        └──────┘
```

### 2.2 测试结构

```
test/
├── unit/
│   ├── TextChunker.test.ts       # 边界条件：空文本、超长句、重叠窗口
│   ├── Sanitizer.test.ts         # HTML/Emoji/ToolMarker 净化
│   ├── EPAModule.test.ts         # PCA 投影、逻辑深度计算
│   ├── ResidualPyramid.test.ts   # Gram-Schmidt 正交化
│   ├── TagMemoEngine.test.ts     # LIF 脉冲扩散、动态加权
│   ├── ResultDeduplicator.test.ts # SVD 去重
│   └── vector-utils.test.ts      # 余弦相似度、加权平均
├── integration/
│   ├── MemoryDatabase.test.ts    # CRUD + 事务
│   ├── VectorIndex.test.ts       # HNSW 搜索
│   ├── IngestionPipeline.test.ts # 端到端摄入
│   ├── Retriever.test.ts         # KNN/TagMemo/Hybrid 检索
│   └── Degradation.test.ts       # 退化策略
└── e2e/
    └── pi-integration.test.ts    # PI Extension 完整流程
```

### 2.3 测试要求

- **单元测试**：纯逻辑模块必须有测试（EPA、ResidualPyramid、TagMemoEngine）
- **集成测试**：涉及 I/O 的模块（Database、VectorIndex、EmbeddingClient）
- **E2E 测试**：Phase 3 完成前添加
- **快照测试**：不推荐（向量结果易波动）
- **Mock 策略**：仅 Mock 外部 API 和 native 模块

---

## 3. 代码审查清单

### PR 提交前（作者自查）

- [ ] 代码通过所有门禁
- [ ] 新增/修改的公开 API 有 JSDoc
- [ ] 敏感信息绝不硬编码（API key 等）
- [ ] 新依赖有合理解释
- [ ] CHANGELOG.md 已更新
- [ ] 相关 ADR 已创建（如果是架构变更）

### PR 审查时（Reviewer 关注）

- [ ] 逻辑正确性
- [ ] 错误处理覆盖（try-catch、空值保护）
- [ ] 性能：无 N+1 查询、无同步阻塞
- [ ] 安全：无 SQL 注入、无路径遍历
- [ ] 退化策略：高级功能不可用时是否正确回退
- [ ] 测试覆盖新代码路径

---

## 4. 错误处理规范

### 4.1 错误分类

| 类型 | 处理方式 | 示例 |
|------|----------|------|
| **致命错误** | 抛出异常，MemorySystem 标记 unhealthy | SQLite 损坏且无法修复 |
| **可恢复错误** | 捕获 + 退化 + 日志警告 | Embedding API 超时 → 使用缓存 |
| **业务错误** | 返回 Result 类型（Error | Success） | 搜索无结果 |
| **静默跳过** | 不报错，日志 debug | 单条文档向量化失败 |

### 4.2 退化处理模板

```typescript
async search(query: string, options: SearchOptions): Promise<SearchResult[]> {
  // L0: 检查前置条件
  if (!this.initialized) throw new MemorySystemError('NOT_INITIALIZED');
  
  // L1: 尝试完整浪潮管线
  if (options.strategy === 'tagmemo' && this.tagMemoEngine?.isReady()) {
    try {
      return await this.tagMemoSearch(query, options);
    } catch (e) {
      this.logger.warn('TagMemo search failed, degrading to KNN', e);
      // 退化到 KNN
    }
  }
  
  // L2: 基础 KNN
  return await this.knnSearch(query, options);
}
```

---

## 5. 性能监控

### 5.1 关键指标

| 指标 | 采集方式 | 告警阈值 |
|------|----------|----------|
| 检索延迟 (p95) | 每次 search() 计时 | > 1s |
| 摄入吞吐 | 每次 ingestBatch() 计时 | < 5 docs/s |
| 缓存命中率 | 每次 embedText() 计数 | < 50% |
| 索引大小 | getStats() | > 100万 chunks |
| 数据库大小 | fs.stat | > 10GB |

### 5.2 日志规范

```typescript
// 关键事件
logger.info(`[MemorySystem] Initialized. ${stats.totalChunks} chunks, ${stats.totalTags} tags`);

// 退化事件
logger.warn(`[Retriever] TagMemo unavailable (tags=${tagCount}), using KNN fallback`);

// 性能
logger.debug(`[Retriever] search completed in ${elapsed}ms, returned ${results.length} results`);

// 错误
logger.error(`[EmbeddingClient] API error after ${retries} retries: ${message}`);
```

---

## 6. 安全检查清单

| # | 检查项 |
|---|--------|
| S1 | API Key 不硬编码，从环境变量或配置对象读取 |
| S2 | 文件路径做规范化，防止路径遍历 (`../../etc/passwd`) |
| S3 | SQLite 使用参数化查询，防止 SQL 注入 |
| S4 | 用户输入做长度限制（防止 OOM） |
| S5 | Embedding API 调用做速率限制（防止账单爆炸） |
