# PI Agent 审查提示词

> 使用方式：在新 PI 会话中粘贴以下内容。

---

你在做**架构审查**。请阅读 `/Users/yuye/AILearning/memory-system/` 目录下的所有文档，逐项审查并给出结构化意见。

## 审查范围

### 1. 架构设计（`docs/architecture.md`）

- [ ] 四层分离（Ingestion / Storage / Retrieval / Integration）是否合理？层间边界是否清晰？
- [ ] `MemorySystem` 公开接口设计是否完备？有没有遗漏的关键方法？
- [ ] `SearchOptions` / `IngestOptions` 参数设计是否合理？
- [ ] SQLite Schema（chunks/files/tags/file_tags/embedding_cache）是否有冗余或遗漏字段？
- [ ] 检索管线（Sanitizer → Embed → Search → Rerank → Dedup → Decay → Merge）顺序是否最优？
- [ ] 退化策略矩阵是否覆盖所有边界情况（冷启动、API 不可用、索引损坏）？
- [ ] 目录结构（`src/` 下的模块划分）是否符合关注点分离原则？

### 2. 开发流程（`docs/roadmap.md` + `docs/quality-control.md`）

- [ ] Phase 1-4 的划分和依赖关系是否正确？有没有前置依赖缺失？
- [ ] 验收标准是否具体可验证？
- [ ] 质量门禁（代码/性能/设计/退化）是否可执行？
- [ ] 测试金字塔比例（75% 单元 / 20% 集成 / 5% E2E）是否合理？
- [ ] 代码审查清单是否覆盖关键风险点？
- [ ] 性能指标阈值（检索<500ms、摄入>10 docs/s、缓存命中率>80%）是否合理？
- [ ] 安全检查清单是否充分？

### 3. Git 管理（`docs/git-strategy.md`）

- [ ] 分支模型（main → develop → feature/*）是否适合小团队（1-3 人）？
- [ ] Conventional Commits 规范是否合理？
- [ ] PR 模板是否信息充分？
- [ ] CI/CD（GitHub Actions）配置是否合理？
- [ ] 版本规划（0.1.0 → 0.2.0 → 0.3.0 → 1.0.0）是否对应正确的里程碑？

### 4. 开发规范（`docs/dev-guidelines.md`）

- [ ] TypeScript 规范（类型定义、命名约定、导入顺序）是否合理？
- [ ] 模块开发模板是否清晰可用？
- [ ] 错误处理规范（错误分类、退化模板）是否完整？
- [ ] 数据库操作规范（事务、预编译、WAL）是否正确？
- [ ] Embedding API 调用规范（批处理、缓存、重试）是否最佳实践？

### 5. Agent 交接（`AGENTS.md`）

- [ ] 新 Agent 读完 AGENTS.md 能否高效接手？
- [ ] 关键文件地图是否准确且完整？
- [ ] 待办事项列表是否具体可执行？
- [ ] VCP 源码和 PI 文档的引用路径是否正确？
- [ ] 是否遗漏对关键概念的简短解释（浪潮算法、EPA、LIF 等）？

### 6. 文档完整性

- [ ] 是否遗漏任何关键文档？（例如：API 参考文档、故障排除指南、贡献指南）
- [ ] 文档间是否存在矛盾？
- [ ] 所有文档的内部链接是否有效？
- [ ] README.md 是否能让人 30 秒内理解项目是什么？

### 7. 分析报告（`docs/analysis/2026-05-18-vcp-pi-context-analysis.md`）

- [ ] VCP 和 PI 的上下文处理描述是否准确？
- [ ] "不会本质性干扰"的结论是否论证充分？
- [ ] VCP 能力迁移清单的分类是否合理？
- [ ] 架构设计方案是否可行？
- [ ] 关键风险的缓解措施是否足够？

---

## 输出格式

请用以下格式输出审查结果：

```
## 审查总结
（一段话概括整体评价）

## 逐项审查

### 1. 架构设计
- ✅ 做得好的地方
- ⚠️ 需要关注的问题
- ❌ 必须修复的问题

### 2. 开发流程
- ✅ / ⚠️ / ❌

### 3. Git 管理
- ✅ / ⚠️ / ❌

### 4. 开发规范
- ✅ / ⚠️ / ❌

### 5. Agent 交接
- ✅ / ⚠️ / ❌

### 6. 文档完整性
- ✅ / ⚠️ / ❌

### 7. 分析报告
- ✅ / ⚠️ / ❌

## 改进建议（优先级排序）
1. [P0] 必须修复
2. [P1] 强烈建议
3. [P2] 锦上添花
```

---

## 参考信息

- **项目路径**: `/Users/yuye/AILearning/memory-system/`
- **VCP 源码**: `/Users/yuye/AILearning/VCPToolBox/`
- **PI 文档**: `/opt/homebrew/lib/node_modules/@earendil-works/pi-coding-agent/docs/`
- **目标用户**: 熟悉 TypeScript/Node.js 的开发者，熟悉向量检索/RAG 概念
- **项目阶段**: 架构设计完成，尚未开始编码
