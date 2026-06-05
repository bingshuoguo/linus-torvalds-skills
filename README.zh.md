# Linus 风格工程品味 Skills

一组面向 Claude Code、Codex 和 Cursor 的行为准则，灵感来自 Linus Torvalds 的工程品味：数据结构优先、兼容性神圣、务实实现、毫不留情地削减复杂度，并产出可维护、健壮、适合生产环境的代码。

[English](./README.md) | 简体中文

## 问题所在

LLM 编码 Agent 常见的问题是：

- 围绕想象中的未来需求设计技术方案。
- 写 spec 和 plan 时掩盖数据所有权、兼容性和边界不清的问题。
- 用更多分支修补坏数据结构。
- 为想象中的未来需求过度设计。
- 为实现细节写测试，而不是为真实行为写测试。
- 顺手重构无关代码，却漏掉兼容性风险。
- 用理论正确压过已有用户行为。
- 只审查语法和局部代码，没看到底层设计味道不对。

## 解决方案

一个贯穿完整开发生命周期的可复用 skill：

| 原则 | 解决什么 |
| --- | --- |
| **Good Taste** | 特殊情况、别扭的数据结构、分支堆叠 |
| **Never Break Userspace** | 行为回归和不兼容的“清理” |
| **Pragmatism** | 想象问题和学院派架构 |
| **Simplicity Obsession** | 深层缩进、臃肿 API、无意义抽象 |

## 什么时候使用

当需要 Agent 做这些事情时使用：

- 设计技术方案。
- 编写 spec 或开发计划。
- 进行 test-driven development。
- 编写生产代码。
- 重构或优化代码。
- 审查代码并判断实现品味。
- 提升可维护性、健壮性、简洁性或向后兼容性。

## 四个原则

### 1. Good Taste

通过改善数据结构消灭边界情况。好代码让常见操作变得显然、直接、无需特殊分支。

### 2. Never Break Userspace

已有行为就是契约。任何破坏用户的改动都是 bug，哪怕它看起来“理论上更正确”。

### 3. Pragmatism

解决真实问题。拒绝只靠“未来灵活性”“架构优雅”“理论纯粹”支撑的复杂度。

### 4. Simplicity Obsession

函数要短，所有权要清晰，缩进要浅。复杂度是多数 bug 的根。

## 输出模式

这个 skill 可以约束不同工程阶段的输出：

- **Spec Judgment**：检查 spec 是否说清真实数据、行为、非目标和兼容性风险。
- **Plan Judgment**：检查计划是否围绕数据结构、行为、测试和迁移安排工作。
- **Implementation Guidance**：明确数据结构、不变量、直线代码路径、测试和兼容性契约。
- **Refactoring Guidance**：判断重构是否真的降低复杂度，并且不改变已有行为。
- **TDD Guidance**：让测试聚焦真实行为和回归风险，而不是实现细节。
- **Code Review Output**：评价代码品味，指出致命问题，给出最小可维护修复。

## 安装

**选项 A：Claude Code 插件（推荐）**

在 Claude Code 中，先将这个仓库添加为插件市场：

```text
/plugin marketplace add bingshuoguo/linus-torvalds-skills
```

然后安装插件：

```text
/plugin install linus-torvalds-skills@linus-torvalds-skills
```

重新加载插件，让 skill 生效：

```text
/reload-plugins
```

插件市场元数据位于：

```text
.claude-plugin/marketplace.json
```

skill 入口位于：

```text
skills/linus-guidelines/SKILL.md
```

**选项 B：按项目使用**

复制或合并 [`linus-guidelines.md`](./linus-guidelines.md) 到目标项目的指令文件中。

**私有仓库说明：** 当前仓库默认是 private。Claude Code 只能在具备 `bingshuoguo/linus-torvalds-skills` 访问权限的环境中安装它。如果希望任何人都能直接安装，需要将仓库改为 public。

## 在 Cursor 中使用

本仓库包含 Cursor 项目规则：[`.cursor/rules/linus-guidelines.mdc`](./.cursor/rules/linus-guidelines.mdc)。在 Cursor 中打开该目录后，规则会以 `alwaysApply: true` 自动应用。

详情见 [CURSOR.md](./CURSOR.md)。

## 如何判断它在起作用

如果 Agent 的方案、计划、实现和审查出现这些特征，说明准则在发挥作用：

- 从数据结构和兼容性风险开始看问题。
- 拒绝投机式抽象。
- 优先删除特殊情况，而不是增加条件分支。
- 为真实行为和回归风险写测试。
- 只在能降低复杂度或修正数据模型时重构。
- 在提出清理前先指出破坏风险。
- 给出小而务实的修复，而不是大范围重写。

## 许可

MIT
