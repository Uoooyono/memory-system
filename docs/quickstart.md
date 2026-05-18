# 快速开始（开发环境）

**目标**: 5 分钟内从零搭建开发环境并运行第一个测试。

---

## 前置条件

```bash
# 确保 Node.js ≥ 18
node -v    # 应该 ≥ 18.0.0

# 确保 npm ≥ 9
npm -v     # 应该 ≥ 9.0.0

# 可选：检查 Rust（仅编译 Vexus 时需要）
rustc --version
```

## 克隆 & 安装

```bash
cd /Users/yuye/AILearning
git clone <repo-url> memory-system
cd memory-system
npm install
```

## 配置

```bash
# 复制环境变量模板
cp .env.example .env

# 编辑 .env（至少需要 API Key）
# EMBEDDING_API_KEY=sk-xxx
# EMBEDDING_API_URL=https://api.openai.com
# EMBEDDING_MODEL=text-embedding-3-small
# VECTORDB_DIMENSION=1536
```

## 验证

```bash
# 运行测试
npm test

# TypeScript 编译检查
npm run build

# Lint 检查
npm run lint
```

## 项目结构速览

```
memory-system/
├── src/
│   ├── index.ts              # MemorySystem 主入口
│   ├── ingestion/            # 数据摄入
│   ├── storage/              # 存储与索引
│   ├── retrieval/            # 检索
│   ├── enhancement/          # 增强算法（EPA, TagMemo, etc.）
│   └── utils/                # 向量数学、token 计数等工具
├── test/
│   ├── unit/
│   └── integration/
├── docs/                     # 项目文档
│   ├── architecture.md       # 架构设计（必读）
│   ├── roadmap.md            # 路线图
│   ├── quality-control.md    # 质量控制
│   ├── dev-guidelines.md     # 开发指南
│   └── git-strategy.md       # Git 策略
└── native/                   # Vexus 预编译二进制
```

## 第一个任务

如果你是首次接手本项目的 Agent/开发者：

1. **必读文档**: `AGENTS.md` → `docs/architecture.md` → `docs/analysis/2026-05-18-vcp-pi-context-analysis.md`
2. **查看路线图**: `docs/roadmap.md` 了解当前阶段和待办事项
3. **研究参考实现**: VCPToolBox 源码在 `/Users/yuye/AILearning/VCPToolBox/`
4. **开始 Phase 1 第一个任务**: 创建 `src/ingestion/TextChunker.ts`

## 可用命令

| 命令 | 说明 |
|------|------|
| `npm test` | 运行所有测试 |
| `npm run test:watch` | 监听模式 |
| `npm run build` | TypeScript 编译 |
| `npm run lint` | ESLint 检查 |
| `npm run lint:fix` | ESLint 自动修复 |
| `npm run typecheck` | 仅类型检查（不输出文件） |
