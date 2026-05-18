# ADR-001: Memory System 作为独立 npm 包

**日期**: 2026-05-18  
**状态**: ✅ 采纳

---

## 背景

需要将 VCPToolBox 中的长期记忆管理算法（浪潮算法、EPA、残差金字塔等）迁移到 PI 生态中。面临核心架构选择：

- **方案 A**: 作为 PI 的内嵌模块（直接写在 PI Extension 中）
- **方案 B**: 作为独立 npm 包（PI 通过 Extension 消费）

## 决策

**选择方案 B：Memory System 作为独立 npm 包。**

## 理由

### 1. 关注点分离
Memory System 的核心职责（向量检索、语义增强、知识摄入）与 PI 的核心职责（Agent 循环、工具执行、会话管理）正交。独立包避免职责混杂。

### 2. PI 设计哲学一致
PI 明确跳过了 sub-agent、plan mode 等内置复杂功能，鼓励通过 Extensions 和 Pi Packages 扩展。Memory System 作为独立包完全符合 PI "最小内核 + 外围扩展"的设计哲学。

### 3. 独立演进
Memory System 有自己的版本节奏、依赖、测试策略。独立包允许它在不影响 PI 的情况下迭代。

### 4. 非 PI 场景复用
长期记忆知识库不限于 PI 场景。独立包可以被其他 Agent 框架、CLI 工具、Web 服务使用。

### 5. 测试隔离
独立包的单元测试和集成测试不需要启动 PI，测试更快更稳定。

### 6. 部署灵活性
独立包可以独立部署（例如作为内存服务进程），PI Extension 作为远程客户端。方案 A 做不到这一点。

## 备选方案

### 方案 A: PI 内嵌模块

**优点**:
- 集成简单，不需要跨包通信
- 共享 PI 的配置和生命周期

**缺点**:
- 紧耦合，Memory System 的 bug 可能影响 PI 稳定性
- 不能独立发布和版本管理
- 不能用于非 PI 场景
- 测试需要 PI 环境
- 违反 PI "最小内核"哲学

**为什么不选**: 长期来看弊大于利。PI 内嵌模块适合简单功能（如 confirm-destructive、permission-gate），不适合 Memory System 这种复杂度和代码量都很大的子系统。

## 后果

### 正面
- ✅ Memory System 可作为独立 pi package 分发
- ✅ 独立版本管理和发布周期
- ✅ 独立测试，更快 CI
- ✅ 可被非 PI 项目使用
- ✅ PI 核心保持轻量

### 负面
- ⚠️ 需要维护跨包类型一致性（Memory System 的类型定义需在 PI Extension 中引用）
- ⚠️ PI Extension 需要声明对 Memory System 的依赖
- ⚠️ 开发者需要理解两个包的交互方式

### 缓解措施
- Memory System 提供稳定的公开 API，语义化版本控制
- PI Extension "memory-bridge" 作为薄适配层，版本锁定 Memory System
- 在 AGENTS.md 和文档中清晰说明两个包的关系

---

## 相关决策

- (待定) ADR-002: VexusIndex 作为可选依赖的策略
- (待定) ADR-003: 跨进程 vs 同进程架构选择
