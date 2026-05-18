# Git 管理策略

**版本**: 1.0  
**日期**: 2026-05-18

---

## 1. 分支模型

采用简化版 Git Flow：

```
main
  │
  ├── develop
  │     │
  │     ├── feature/phase-1-core
  │     ├── feature/tagmemo-engine
  │     ├── feature/pi-integration
  │     └── feature/knowledge-graph
  │
  └── hotfix/*
```

### 1.1 分支说明

| 分支 | 用途 | 保护 | 合并到 |
|------|------|------|--------|
| `main` | 稳定发布版本 | ✅ 保护 | — |
| `develop` | 集成分支 | — | `main` |
| `feature/*` | 功能开发 | — | `develop` |
| `hotfix/*` | 紧急修复 | — | `main` + `develop` |
| `release/*` | 发布候选 | — | `main` |

### 1.2 分支命名

```
feature/<phase>-<描述>    # feature/phase-1-text-chunker
feature/<模块名>          # feature/tagmemo-engine
hotfix/<问题描述>         # hotfix/embedding-timeout
release/<版本号>          # release/1.0.0
```

---

## 2. Commit 规范

采用 [Conventional Commits](https://www.conventionalcommits.org/zh-hans/)：

```
<type>(<scope>): <description>

[optional body]
[optional footer]
```

### 2.1 Type

| Type | 说明 |
|------|------|
| `feat` | 新功能 |
| `fix` | Bug 修复 |
| `docs` | 文档变更 |
| `test` | 测试变更 |
| `refactor` | 代码重构（无功能变更） |
| `perf` | 性能优化 |
| `chore` | 构建/工具变更 |
| `style` | 代码风格（不影响逻辑） |

### 2.2 Scope

| Scope | 说明 |
|------|------|
| `ingestion` | 数据摄入层 |
| `storage` | 存储层 |
| `retrieval` | 检索层 |
| `enhancement` | 增强算法层 |
| `pi-bridge` | PI 集成层 |
| `docs` | 文档 |
| `infra` | 基础设施 |

### 2.3 示例

```
feat(storage): add embedding cache with LRU eviction

Implemented LRU cache backed by content hash (SHA-256).
Cache evicts oldest 20% entries when exceeding maxSize.

Closes #12
```

```
fix(retrieval): handle empty search results gracefully

Previously returned HTTP 500 when no results found.
Now returns empty array with debug log.

Fixes #23
```

---

## 3. PR 流程

### 3.1 提交前

1. 分支基于 `develop` 最新提交
2. 代码通过本地门禁（`npm test && npm run lint`）
3. Commit message 符合规范
4. CHANGELOG.md 已更新（Unreleased 区域）

### 3.2 PR 标题

```
<type>(<scope>): <简短描述>
```

### 3.3 PR 描述模板

```markdown
## 变更概述
简要说明这个 PR 做了什么

## 关联 Issue
Closes #xxx

## 测试
- [ ] 单元测试通过
- [ ] 集成测试通过
- [ ] 手动测试通过（描述测试场景）

## 质量门禁
- [ ] TypeScript 零错误
- [ ] ESLint 零错误
- [ ] 覆盖率 ≥ 80%
- [ ] 无 console.log 残留

## 退化行为
- [ ] 冷启动正常
- [ ] API 不可用时正常退化
- [ ] 高级模块不可用时不阻塞
```

### 3.4 合并策略

- **Squash Merge**（推荐）：将 PR 所有 commit 合并为一个
- 合并到 `develop` 后自动触发 CI
- `develop` → `main` 通过 Release PR，使用 Merge Commit

---

## 4. 版本管理

### 4.1 语义化版本

```
MAJOR.MINOR.PATCH
  │     │     │
  │     │     └─ 修复: 向后兼容的 bug 修复
  │     └─────── 功能: 向后兼容的新功能
  └───────────── 破坏性: 不向后兼容的 API 变更
```

### 4.2 发布流程

```bash
# 1. 确保 develop 通过所有门禁
# 2. 创建 release PR: develop → main
# 3. 合并后打标签
git checkout main
git pull
npm version patch  # 或 minor / major
git push --tags

# 4. 发布到 npm
npm publish

# 5. 合并 main 回 develop
git checkout develop
git merge main
git push
```

### 4.3 阶段版本规划

| 版本 | 内容 |
|------|------|
| `0.1.0` | Phase 1 完成：基础核心 |
| `0.2.0` | Phase 2 完成：浪潮算法 |
| `0.3.0` | Phase 3 完成：PI 集成 |
| `1.0.0` | Phase 4 完成：稳定发布 |

---

## 5. CI/CD

### 5.1 GitHub Actions（计划）

```yaml
name: CI
on:
  pull_request:
    branches: [develop, main]
  push:
    branches: [develop, main]

jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        node-version: [18, 20, 22]
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node-version }}
      - run: npm ci
      - run: npm run lint
      - run: npm test -- --coverage
      - run: npm run build

  publish:
    needs: test
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          registry-url: 'https://registry.npmjs.org'
      - run: npm ci
      - run: npm run build
      - run: npm publish
        env:
          NODE_AUTH_TOKEN: ${{ secrets.NPM_TOKEN }}
```

---

## 6. .gitignore 策略

已配置的忽略项见项目根目录 `.gitignore`。

关键原则：
- ✅ 提交：`package.json`、`package-lock.json`、源码、预编译 `.node`
- ❌ 忽略：`node_modules/`、`.env`、`memory-data/`、运行时产物

---

## 7. 协同约定

- **一个 PR 一个关注点**：不混入无关变更
- **先写测试再写代码**（TDD 推荐但不强制）
- **破坏性变更必须写 ADR 并在 CHANGELOG 标记**
- **Review 24 小时内响应**
- **main 分支只接受 Release PR，不直接推送**
