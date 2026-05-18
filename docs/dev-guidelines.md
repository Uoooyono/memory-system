# 开发指南

**版本**: 1.0  
**日期**: 2026-05-18

---

## 1. 环境搭建

### 1.1 前置要求

- Node.js ≥ 18
- npm ≥ 9
- Rust (仅编译 Vexus 时需要，运行时可使用预编译二进制)
- 有效的 Embedding API Key（OpenAI 兼容）

### 1.2 安装

```bash
git clone <repo-url> memory-system
cd memory-system
npm install
```

### 1.3 配置

```bash
cp .env.example .env
# 编辑 .env 填入 Embedding API 配置
```

```env
EMBEDDING_API_KEY=sk-xxx
EMBEDDING_API_URL=https://api.openai.com
EMBEDDING_MODEL=text-embedding-3-small
VECTORDB_DIMENSION=1536
MEMORY_STORE_PATH=./memory-data
```

### 1.4 验证

```bash
npm test        # 运行所有测试
npm run build   # TypeScript 编译
npm run lint    # ESLint 检查
```

---

## 2. TypeScript 规范

### 2.1 类型定义

- 所有公开 API 必须有完整的 TypeScript 类型
- 禁止使用 `any`（除非是与 native 模块交互的边界）
- 使用 `interface` 定义对象形状，`type` 定义联合/交叉类型

### 2.2 命名约定

| 类型 | 约定 | 示例 |
|------|------|------|
| 文件名 | PascalCase（类）/ camelCase（工具） | `TagMemoEngine.ts` / `vector-utils.ts` |
| 类 | PascalCase | `MemorySystem` |
| 接口 | PascalCase（无 I 前缀） | `SearchOptions` |
| 函数/变量 | camelCase | `embedText()` |
| 常量 | UPPER_SNAKE_CASE | `MAX_BATCH_SIZE` |
| 私有成员 | 无下划线前缀（用 `private` 关键字） | `private db: Database` |

### 2.3 导入顺序

```typescript
// 1. Node 内置模块
import path from 'node:path';

// 2. 第三方包
import Database from 'better-sqlite3';

// 3. 内部模块（相对路径）
import { TextChunker } from './ingestion/TextChunker';
import type { SearchOptions } from './types';
```

---

## 3. 模块开发模式

### 3.1 新模块模板

```typescript
/**
 * ModuleName - 一句话描述
 *
 * 详细说明（可选）
 */
export class ModuleName {
  private readonly config: Required<ModuleConfig>;
  private initialized = false;

  constructor(config: ModuleConfig = {}) {
    this.config = { ...DEFAULT_CONFIG, ...config };
  }

  async initialize(): Promise<void> {
    if (this.initialized) return;
    // 初始化逻辑
    this.initialized = true;
  }

  async shutdown(): Promise<void> {
    if (!this.initialized) return;
    // 清理逻辑
    this.initialized = false;
  }

  // 公开方法...
}

export interface ModuleConfig {
  /** 参数说明 */
  option?: string;
}

const DEFAULT_CONFIG: Required<ModuleConfig> = {
  option: 'default',
};
```

### 3.2 依赖注入

MemorySystem 作为顶层容器，通过构造函数向下传递依赖：

```typescript
// ✅ 推荐：构造函数注入
class TagMemoEngine {
  constructor(
    private db: Database,
    private vectorIndex: VectorIndex,
    private epa: EPAModule,
    config: TagMemoConfig
  ) {}
}

// ❌ 避免：全局单例或 require 内部模块
```

### 3.3 异步约定

- I/O 操作全部 async/await
- CPU 密集型计算（向量数学）使用同步方法
- 初始化方法必须是 async

---

## 4. 错误处理

### 4.1 自定义错误

```typescript
export class MemorySystemError extends Error {
  constructor(
    public code: string,
    message: string,
    public cause?: Error
  ) {
    super(`[MemorySystem:${code}] ${message}`);
    this.name = 'MemorySystemError';
  }
}

throw new MemorySystemError(
  'EMBEDDING_FAILED',
  `Failed to vectorize text (hash: ${hash})`,
  originalError
);
```

### 4.2 Result 类型（用于非致命错误）

```typescript
export type Result<T, E = Error> =
  | { ok: true; value: T }
  | { ok: false; error: E };

// 使用
const result = await memory.search('query');
if (result.ok) {
  console.log(result.value);
} else {
  console.error(result.error);
}
```

---

## 5. 数据库操作

### 5.1 事务

```typescript
// 所有写操作必须包事务
const insertChunk = this.db.transaction((chunk: ChunkInput) => {
  // 多条 SQL 语句
  const fileId = insertFile.get({ ... });
  const chunkId = insertChunk.run({ ... });
  insertFileTags.run({ ... });
  return chunkId;
});
```

### 5.2 预编译语句

```typescript
// ✅ 推荐：预编译 + 复用
const stmt = this.db.prepare('SELECT * FROM chunks WHERE file_id = ?');

// ❌ 避免：每次拼接 SQL
this.db.prepare(`SELECT * FROM chunks WHERE file_id = ${fileId}`);
```

### 5.3 WAL 模式

```typescript
this.db.pragma('journal_mode = WAL');
this.db.pragma('synchronous = NORMAL');
this.db.pragma('foreign_keys = ON');
```

---

## 6. 嵌入 API 调用

### 6.1 批处理

```typescript
// ✅ 推荐：批量调用
const vectors = await embeddingClient.embedBatch(texts);

// ❌ 避免：循环单条调用
for (const text of texts) {
  const vec = await embeddingClient.embedSingle(text); // N 次网络请求
}
```

### 6.2 缓存

```typescript
// 每次调用前先查缓存
const hash = sha256(text);
const cached = embeddingCache.get(hash);
if (cached) return cached;
// ... API 调用 ...
embeddingCache.set(hash, vector);
```

### 6.3 重试

```typescript
// 429 限流：指数退避重试
const RETRY_DELAYS = [1000, 3000, 9000];
for (let i = 0; i <= retries; i++) {
  try {
    return await fetch(/* ... */);
  } catch (e) {
    if (i === retries) throw e;
    await sleep(RETRY_DELAYS[i]);
  }
}
```

---

## 7. Git 工作流

详见 [git-strategy.md](git-strategy.md)

简要：
- `main` — 稳定发布分支
- `develop` — 集成分支
- `feature/*` — 功能开发分支
- PR + 审查 + 门禁通过 → 合并

---

## 8. 发布

```bash
npm version patch|minor|major   # 更新版本号
npm run build                   # 编译
npm publish                     # 发布到 npm
git push --tags                 # 推送标签
```
