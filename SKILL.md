---
name: copilot-cli
description: GitHub Copilot CLI 最佳实践指南 — 涵盖环境配置、自定义指令、模型选择、Plan 模式、无限会话、任务委派、多仓库工作流、团队规范等。当用户询问 Copilot CLI 使用技巧、配置、工作流或最佳实践时调用此 skill。
author: wedaren
version: "0.1.0"
tags:
  - copilot
  - github
  - cli
  - best-practices
  - ai-coding
  - agentic
---

# GitHub Copilot CLI — Best Practices

**Reference:** [GitHub Docs — Copilot CLI Best Practices](https://docs.github.com/en/copilot/how-tos/copilot-cli/cli-best-practices)

GitHub Copilot CLI 是一个终端原生的 AI 编程助手，具备 agentic 能力，可以自主完成编码任务。以下是充分利用 Copilot CLI 的最佳实践。

---

## 1. 环境定制

### 自定义指令文件

Copilot CLI 自动读取多层级指令文件，可在组织和仓库级别定义规范。

**支持的位置（按发现顺序）：**

| 位置 | 作用域 |
|------|--------|
| `~/.copilot/copilot-instructions.md` | 全局（所有会话） |
| `.github/copilot-instructions.md` | 仓库级 |
| `.github/instructions/**/*.instructions.md` | 仓库级（模块化） |
| `AGENTS.md`（Git 根目录或 cwd） | 仓库级 |
| `Copilot.md`, `GEMINI.md`, `CODEX.md` | 仓库级 |

**关键规则：** 仓库指令始终优先于全局指令。

#### 示例 `.github/copilot-instructions.md`

```markdown
## Build Commands
- `npm run build` - Build the project
- `npm run test` - Run all tests
- `npm run lint:fix` - Fix linting issues

## Code Style
- Use TypeScript strict mode
- Prefer functional components over class components
- Always add JSDoc comments for public APIs

## Workflow
- Run `npm run lint:fix && npm test` after making changes
- Commit messages follow conventional commits format
- Create feature branches from `main`
```

> 指令应简洁且可操作，过长的指令会降低效果。

### 工具权限配置

管理 Copilot 可以无需确认执行的工具。

```bash
# 重置已批准的工具
/reset-allowed-tools

# 通过 CLI 标志预配置
copilot --allow-tool='shell(git:*)' --deny-tool='shell(git push)'
```

**常用权限模式：**

| 模式 | 说明 |
|------|------|
| `shell(git:*)` | 允许所有 Git 命令 |
| `shell(npm run:*)` | 允许所有 npm 脚本 |
| `shell(npm run test:*)` | 允许 npm 测试命令 |
| `write` | 允许文件写入 |

### 模型选择

使用 `/model` 根据任务复杂度选择模型：

| 模型 | 最适合 | 权衡 |
|------|--------|------|
| **Claude Opus 4.5**（默认） | 复杂架构、困难调试、精细重构 | 最强但消耗更多 premium 请求 |
| **Claude Sonnet 4.5** | 日常编码、常规任务 | 快速、高效，处理大多数工作 |
| **GPT-5.2 Codex** | 代码生成、代码审查、直接实现 | 适合审查其他模型生成的代码 |

**建议：**
- **Opus 4.5**：深度推理、复杂系统设计、微妙 bug 调查、大量上下文理解
- **Sonnet 4.5**：日常任务，速度和成本效率优先
- **Codex**：大量代码生成，以及作为 second opinion 审查其他模型的代码
- 可在会话中途使用 `/model` 切换模型

---

## 2. 先规划再编码

### Plan 模式

**模型在有具体计划时成功率更高。** Plan 模式让 Copilot 在写代码前先创建结构化实施方案。

- **Shift+Tab**：在普通模式和 Plan 模式之间切换
- **`/plan`**：在普通模式中触发计划工作流

```
/plan Add OAuth2 authentication with Google and GitHub providers
```

**Plan 模式流程：**
1. Copilot 分析请求和代码库
2. 提出澄清问题以对齐需求
3. 创建带复选框的结构化计划
4. 保存计划到 `plan.md`
5. 等待批准后再实施

使用 **Ctrl+y** 在默认编辑器中查看和编辑计划。

### 何时使用 Plan 模式

| 场景 | 使用 Plan？ |
|------|------------|
| 复杂的多文件变更 | 是 |
| 多处触点的重构 | 是 |
| 新功能实现 | 是 |
| 快速 bug 修复 | 否 |
| 单文件变更 | 否 |

### 推荐工作流：探索 → 规划 → 编码 → 提交

1. **探索**：`Read the authentication files but don't write code yet`
2. **规划**：`/plan Implement password reset flow`
3. **审查**：检查计划，提出修改建议
4. **实施**：`Proceed with the plan`
5. **验证**：`Run the tests and fix any failures`
6. **提交**：`Commit these changes with a descriptive message`

---

## 3. 利用无限会话

### 自动上下文管理

Copilot CLI 支持**无限会话**，通过智能压缩自动管理上下文，在保留关键信息的同时总结历史对话。

**会话存储位置：**

```
~/.copilot/session-state/{session-id}/
├── events.jsonl      # 完整会话历史
├── workspace.yaml    # 元数据
├── plan.md           # 实施计划（如有）
├── checkpoints/      # 压缩历史
└── files/            # 持久化产物
```

### 会话管理命令

| 命令 | 说明 |
|------|------|
| `/session` | 查看当前会话信息 |
| `/session checkpoints` | 查看会话检查点列表 |
| `/session checkpoints NUMBER` | 查看特定检查点详情 |
| `/session files` | 查看会话临时文件 |
| `/session plan` | 查看当前计划 |
| `/context` | 可视化上下文使用情况 |
| `/compact` | 手动触发压缩（通常不需要） |

### 保持会话聚焦

- 在不相关任务之间使用 `/clear` 或 `/new`
- 重置上下文可提高响应质量
- 如同与同事开启新对话

---

## 4. 有效委派任务

### `/delegate` 命令

将任务卸载到云端由 Copilot cloud agent 运行，适合：
- 可异步执行的任务
- 对其他仓库的变更
- 不想等待的长耗时操作

```
/delegate Add dark mode support to the settings page
```

Copilot 会创建 PR 并在云端完成变更，你可以继续本地工作。

### 何时使用 `/delegate`

| 使用 `/delegate` | 本地工作 |
|------------------|----------|
| 附属任务 | 核心功能开发 |
| 文档更新 | 调试 |
| 重构独立模块 | 交互式探索 |

---

## 5. 常见工作流

### 代码库入门

加入新项目时使用 Copilot 作为结对编程伙伴：

```
How is logging configured in this project?
What's the pattern for adding a new API endpoint?
Explain the authentication flow
Where are the database migrations?
```

### 测试驱动开发

```
Write failing tests for the user registration flow
```
*审查并批准测试*
```
Now implement code to make all tests pass
```
*审查实现*
```
Commit with message "feat: add user registration"
```

### 代码审查

```
/review Use Opus 4.5 and Codex 5.2 to review the changes in my current branch against main. Focus on potential bugs and security issues.
```

### Git 操作

```
What changes went into version 2.3.0?
Create a PR for this branch with a detailed description
Rebase this branch against main
Resolve the merge conflicts in package.json
```

### Bug 调查

```
The /api/users endpoint returns 500 errors intermittently. Search the codebase and logs to identify the root cause.
```

### 重构

```
/plan Migrate all class components to functional components with hooks
```
回答 Copilot 的问题 → 审查计划 → `Implement this plan`

---

## 6. 高级模式

### 多仓库协作

**方式一：从父目录启动**

```bash
cd ~/projects
copilot
```

Copilot 可同时访问所有子仓库，适合微服务架构、跨仓库协调变更。

**方式二：使用 `/add-dir` 扩展访问**

```bash
copilot
/add-dir /Users/me/projects/backend-service
/add-dir /Users/me/projects/shared-libs
/add-dir /Users/me/projects/documentation
```

使用 `/list-dirs` 查看和管理已允许目录。

**跨仓库工作流示例：**

```
I need to update the user authentication API. The changes span:

- @/Users/me/projects/api-gateway (routing changes)
- @/Users/me/projects/auth-service (core logic)
- @/Users/me/projects/frontend (client updates)

Start by showing me the current auth flow across all three repos.
```

### 图片用于 UI 开发

拖放图片到 CLI 或引用图片文件：

```
Implement this design: @mockup.png
Match the layout and spacing exactly
```

### 检查清单驱动大规模迁移

```
Run the linter and write all errors to `migration-checklist.md` as a checklist.
Then fix each issue one by one, checking them off as you go.
```

### 自主任务完成

切换到 autopilot 模式让 Copilot 自主完成任务。使用 `/fleet` 可将任务拆分为并行子任务由 subagent 执行，加速大型任务。

---

## 7. 团队规范

### 推荐仓库配置

创建 `.github/copilot-instructions.md` 包含：
- 构建和测试命令
- 代码风格指南
- 提交前的必要检查
- 架构决策

建立团队约定：
- 何时使用 `/plan`（复杂功能、重构）
- 何时使用 `/delegate`（附属工作）
- AI 辅助代码审查流程

### 安全注意事项

- Copilot CLI 对潜在破坏性操作需要显式批准
- 接受变更前审查所有提议
- 谨慎使用权限白名单
- 永远不要提交密钥（Copilot 会避免，但需人工验证）

### 生产力指标

跟踪以下指标：
- 从 issue 到 PR 的时间
- 合并前迭代次数
- 代码审查反馈周期
- 测试覆盖率提升

---

## 快速参考

### 常用命令

| 命令 | 说明 |
|------|------|
| `/plan` | 进入 Plan 模式 |
| `/model` | 切换模型 |
| `/delegate` | 委派任务到云端 |
| `/review` | 代码审查 |
| `/context` | 查看上下文使用 |
| `/compact` | 手动压缩上下文 |
| `/session` | 会话管理 |
| `/clear` / `/new` | 清除/新建会话 |
| `/add-dir` | 添加工作目录 |
| `/list-dirs` | 列出工作目录 |
| `/fleet` | 并行子任务 |
| `/reset-allowed-tools` | 重置工具权限 |
| `/help` | 查看帮助 |
| `/usage` | 查看使用统计 |
| `/feedback` | 提交反馈 |

### 快捷键

| 快捷键 | 说明 |
|--------|------|
| **Shift+Tab** | 切换 Plan 模式 |
| **Ctrl+y** | 在编辑器中查看/编辑计划 |

### CLI 启动参数

```bash
copilot                                         # 启动 CLI
copilot --allow-tool='shell(git:*)'             # 预设允许的工具
copilot --deny-tool='shell(git push)'           # 预设拒绝的工具
copilot -h                                      # 显示帮助
copilot help config|commands|environment|logging|permissions  # 按主题查看帮助
```

---

## 获取帮助

- CLI 内：`/help`
- 使用统计：`/usage`
- 提交反馈：`/feedback`
- 实践练习：[Creating applications with Copilot CLI](https://github.com/skills/create-applications-with-the-copilot-cli)
- 官方文档：[About GitHub Copilot CLI](https://docs.github.com/en/copilot/concepts/agents/about-copilot-cli)
