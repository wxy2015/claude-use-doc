# Claude Code 官方插件使用手册

> 生成时间: 2026-04-14
> 插件来源: claude-plugins-official 市场

---

## 目录

1. [插件概述](#插件概述)
2. [触发机制分类](#触发机制分类)
3. [自动触发插件](#自动触发插件)
4. [命令触发插件](#命令触发插件)
5. [Agent 触发插件](#agent-触发插件)
6. [Skill 手动加载插件](#skill-手动加载插件)
7. [LSP 语言服务插件](#lsp-语言服务插件)
8. [快速参考表](#快速参考表)

---

## 插件概述

官方插件市场共包含 **36 个插件**，按功能分为以下几类：

| 类型 | 数量 | 说明 |
|------|------|------|
| 自动触发 (Hooks) | 5 | 会话/工具事件时自动执行 |
| 命令触发 (Commands) | 8 | 通过 `/命令名` 手动调用 |
| Agent 触发 | 6 | 通过子代理自动或手动调用 |
| Skill 手动加载 | 7 | 通过 Skill 工具加载 |
| LSP 语言服务 | 12 | 为特定语言提供智能补全 |

---

## 触发机制分类

### 自动触发 (Hooks)

当特定事件发生时自动执行，无需用户干预：

- **SessionStart**: 会话开始时触发
- **PreToolUse**: 工具执行前触发
- **PostToolUse**: 工具执行后触发
- **Stop**: Claude 尝试停止工作时触发
- **UserPromptSubmit**: 用户提交提示时触发

### 命令触发 (/command)

用户在聊天中输入 `/命令名` 来调用：

```
/commit          # 创建 git commit
/code-review     # 审查 PR
/feature-dev     # 开始功能开发
```

### Agent 触发

通过 `Agent` 工具启动子代理，可用于：
- 自动化复杂任务
- 并行执行多个审查
- 专业领域分析

### Skill 手动加载

通过 `Skill` 工具加载专业技能：

```
/skill-creator   # 创建新 skill
/frontend-design # UI/UX 设计
```

---

## 自动触发插件

### 1. explanatory-output-style

**功能**: 添加教学性洞察，解释实现选择和代码模式

**触发方式**: 自动 (SessionStart hook)

**适用场景**:
- 希望了解代码决策原因
- 学习代码库模式
- 教育性编程会话

**使用方法**:
1. 启用插件: `/plugin explanatory-output-style`
2. 会话自动加载教学模式

---

### 2. learning-output-style

**功能**: 交互式学习模式，在决策点请求有意义的代码贡献

**触发方式**: 自动 (SessionStart hook)

**适用场景**:
- 学习新代码库
- 需要参与决策过程
- 教育性编程

**使用方法**:
1. 启用插件: `/plugin learning-output-style`
2. 会话自动进入交互学习模式

---

### 3. hookify

**功能**: 从对话分析或明确指令创建自定义 hooks，防止不良行为

**触发方式**: 自动 (PreToolUse, PostToolUse, Stop, UserPromptSubmit hooks)

**适用场景**:
- 防止 Claude 重复犯同样错误
- 自动拦截危险操作
- 强制代码规范

**配置文件位置**: `.claude/hookify.{规则名}.local.md`

**使用方法**:

```bash
# 创建新规则（从对话分析）
/hookify

# 创建特定规则
/hookify "不要删除测试文件"

# 列出所有规则
/hookify-list

# 配置规则开关
/hookify-configure

# 获取帮助
/hookify-help
```

**规则文件格式**:
```markdown
---
name: my-rule
enabled: true
event: PreToolUse
pattern: "rm -rf"
---

不要执行危险的删除命令
```

---

### 4. ralph-loop

**功能**: 实现 Ralph Wiggum 技术 - 自引用 AI 循环，持续迭代直到完成

**触发方式**: 自动 (Stop hook)

**核心概念**:
```bash
while :; do
  cat PROMPT.md | claude-code --continue
done
```

**适用场景**:
- 大型复杂任务
- 需要多轮迭代改进
- 自动化开发流程

**使用方法**:

```bash
# 启动循环
/ralph-loop "实现用户认证系统" --max-iterations 10

# 取消循环
/cancel-ralph

# 获取帮助
/ralph-help
```

**参数说明**:
- `PROMPT`: 要循环执行的提示
- `--max-iterations N`: 最大迭代次数
- `--completion-promise TEXT`: 完成承诺（仅在真正完成时可输出）

---

### 5. security-guidance

**功能**: 编辑文件时自动提醒潜在安全问题

**触发方式**: 自动 (PreToolUse hook，匹配 Edit|Write)

**检测内容**:
- 命令注入
- XSS 跨站脚本
- SQL 注入
- 不安全代码模式

**适用场景**:
- 编写安全敏感代码
- 代码审查
- 防止引入漏洞

**使用方法**:
1. 启用插件: `/plugin security-guidance`
2. 编辑文件时自动检查安全问题

---

## 命令触发插件

### 6. agent-sdk-dev

**功能**: Claude Agent SDK 开发工具

**触发方式**: 命令 `/new-sdk-app`

**适用场景**:
- 创建新的 Agent SDK 应用
- 开发 AI Agent 应用

**使用方法**:
```bash
/new-sdk-app my-agent-app
```

**流程**:
1. 选择语言 (TypeScript/Python)
2. 配置项目结构
3. 安装依赖
4. 创建示例代码

---

### 7. claude-md-management

**功能**: 维护和改进 CLAUDE.md 文件

**触发方式**: 命令 `/revise-claude-md`

**适用场景**:
- 更新项目记忆
- 捕获会话学习内容
- 保持 CLAUDE.md 时效性

**使用方法**:
```bash
/revise-claude-md
```

**操作流程**:
1. 反思会话中学到的内容
2. 查找 CLAUDE.md 文件
3. 更新相关内容

---

### 8. code-review

**功能**: 使用多个专业 agent 自动审查 PR

**触发方式**: 命令 `/code-review`

**适用场景**:
- PR 代码审查
- 多维度质量检查

**使用方法**:
```bash
/code-review
```

**审查流程**:
1. 检查 PR 是否符合审查条件
2. 查找相关 CLAUDE.md 文件
3. 启动 5 个并行 agent 审查:
   - CLAUDE.md 合规性
   - 明显 bug 扫描
   - Git 历史上下文
   - 相关 PR 评论
   - 代码注释合规
4. 置信度评分 (0-100)
5. 只报告高分问题 (≥80)

---

### 9. commit-commands

**功能**: 简化 Git 工作流

**触发方式**: 命令 `/commit`, `/commit-push-pr`, `/clean-gone`

**适用场景**:
- 快速提交代码
- 一键提交、推送、创建 PR
- 清理已删除的远程分支

**使用方法**:

```bash
# 创建 commit
/commit

# 创建 commit、push、创建 PR (一键三连)
/commit-push-pr

# 清理已删除的远程分支
/clean_gone
```

---

### 10. feature-dev

**功能**: 引导式功能开发工作流

**触发方式**: 命令 `/feature-dev [功能描述]`

**适用场景**:
- 开发新功能
- 系统架构设计
- 代码实现

**使用方法**:
```bash
/feature-dev 用户认证系统
```

**开发阶段**:
1. **Discovery**: 理解需求
2. **Architecture**: 设计架构
3. **Implementation**: 实现代码
4. **Review**: 质量审查

**涉及 Agent**:
- `code-explorer`: 深入分析现有代码
- `code-architect`: 设计功能架构
- `code-reviewer`: 审查代码质量

---

### 11. plugin-dev

**功能**: 插件开发工具包

**触发方式**: 命令 `/create-plugin`

**适用场景**:
- 创建新插件
- 开发 skills、hooks、agents

**使用方法**:
```bash
/create-plugin
/create-plugin 数据验证插件
```

**涉及 Agent**:
- `agent-creator`: 创建新 agent
- `plugin-validator`: 验证插件结构
- `skill-reviewer`: 审查 skill 质量

---

### 12. pr-review-toolkit

**功能**: 全面的 PR 审查工具集

**触发方式**: 命令 `/review-pr [审查方面]`

**适用场景**:
- PR 多维度审查
- 代码质量检查
- 测试覆盖分析

**使用方法**:
```bash
/review-pr              # 全面审查
/review-pr tests        # 只审查测试
/review-pr errors       # 只审查错误处理
/review-pr comments     # 只审查注释
/review-pr types        # 只审查类型设计
/review-pr simplify     # 简化代码
```

**涉及 Agent**:
- `code-reviewer`: 代码审查
- `code-simplifier`: 代码简化
- `comment-analyzer`: 注释分析
- `pr-test-analyzer`: 测试覆盖分析
- `silent-failure-hunter`: 静默失败检测
- `type-design-analyzer`: 类型设计分析

---

## Agent 触发插件

### 13. code-simplifier

**功能**: 简化和优化代码，保持功能不变

**触发方式**: Agent 自动调用

**适用场景**:
- 代码完成后的自动优化
- 提高代码可读性
- 遵循项目规范

**Agent**: `code-simplifier` (Opus 模型)

---

### 14. hookify (Agent)

**功能**: 分析对话找到需要阻止的行为

**Agent**: `conversation-analyzer`

**适用场景**:
- 分析用户挫败信号
- 识别需要 hook 的模式

---

### 15. feature-dev (Agents)

**Agents**:

| Agent | 模型 | 功能 |
|-------|------|------|
| `code-explorer` | Sonnet | 深入分析现有功能实现 |
| `code-architect` | Sonnet | 设计功能架构蓝图 |
| `code-reviewer` | Sonnet | 审查代码质量 |

---

### 16. plugin-dev (Agents)

**Agents**:

| Agent | 功能 |
|-------|------|
| `agent-creator` | 创建新 agent 配置 |
| `plugin-validator` | 验证插件结构正确性 |
| `skill-reviewer` | 审查 skill 质量 |

---

### 17. pr-review-toolkit (Agents)

**Agents**:

| Agent | 颜色 | 功能 |
|-------|------|------|
| `code-reviewer` | 绿色 | 项目规范合规审查 |
| `code-simplifier` | - | 代码简化优化 |
| `comment-analyzer` | 绿色 | 注释准确性和可维护性 |
| `pr-test-analyzer` | 青色 | 测试覆盖质量分析 |
| `silent-failure-hunter` | 黄色 | 静默失败检测 |
| `type-design-analyzer` | 粉色 | 类型设计分析 |

---

## Skill 手动加载插件

### 18. claude-code-setup

**功能**: 分析代码库并推荐自动化配置

**触发方式**: 通过 Skill 工具加载

**适用场景**:
- 新项目初始化
- 发现自动化机会
- 配置 hooks、skills、MCP

---

### 19. frontend-design

**功能**: 前端 UI/UX 实现技能

**触发方式**: Skill 手动加载

**适用场景**:
- UI 组件开发
- 前端样式实现
- 响应式设计

---

### 20. math-olympiad

**功能**: 数学竞赛题解答 (IMO, Putnam, USAMO)

**触发方式**: Skill 手动加载

**特点**:
- 对抗性验证
- 校准弃权而非 bluffing
- 特定失败模式检测

---

### 21. mcp-server-dev

**功能**: MCP 服务器开发指南

**触发方式**: Skill 手动加载

**涵盖内容**:
- 部署模型 (HTTP, MCPB, 本地)
- 工具设计模式
- 认证配置
- 交互式 MCP 应用

---

### 22. playground

**功能**: 创建交互式 HTML playground

**触发方式**: Skill 手动加载

**特点**:
- 单文件自包含
- 可视化控件
- 实时预览
- 复制按钮输出

---

### 23. session-report

**功能**: 生成会话报告

**触发方式**: Skill 手动加载

---

### 24. skill-creator

**功能**: 创建、改进和测试 skills

**触发方式**: Skill 手动加载或 `/skill-creator`

**功能**:
- 从零创建 skill
- 优化现有 skill
- 运行 eval 测试
- 性能基准测试

---

## LSP 语言服务插件

这些插件为特定编程语言提供智能代码补全、类型检查和代码导航。

| 插件 | 语言 | 说明 |
|------|------|------|
| `clangd-lsp` | C/C++ | 使用 clangd 语言服务器 |
| `csharp-lsp` | C# | C# 语言服务 |
| `gopls-lsp` | Go | Go 官方语言服务器 |
| `jdtls-lsp` | Java | Eclipse JDT 语言服务器 |
| `kotlin-lsp` | Kotlin | Kotlin 语言服务 |
| `lua-lsp` | Lua | Lua 语言服务器 |
| `php-lsp` | PHP | PHP 语言服务 |
| `pyright-lsp` | Python | 微软 Pyright 类型检查 |
| `ruby-lsp` | Ruby | Ruby 语言服务 |
| `rust-analyzer-lsp` | Rust | Rust 官方分析器 |
| `swift-lsp` | Swift | Swift 语言服务 |
| `typescript-lsp` | TypeScript/JS | TypeScript 语言服务 |

**使用方法**:
```bash
# 启用特定语言的 LSP
/plugin typescript-lsp
/plugin pyright-lsp
/plugin rust-analyzer-lsp
```

---

## 快速参考表

### 自动触发插件一览

| 插件 | Hook 类型 | 触发时机 |
|------|-----------|----------|
| `explanatory-output-style` | SessionStart | 会话开始 |
| `learning-output-style` | SessionStart | 会话开始 |
| `hookify` | PreToolUse, PostToolUse, Stop, UserPromptSubmit | 全程 |
| `ralph-loop` | Stop | 尝试停止时 |
| `security-guidance` | PreToolUse | 编辑/写入文件时 |

### 命令速查表

| 命令 | 功能 | 所属插件 |
|------|------|----------|
| `/new-sdk-app` | 创建 Agent SDK 应用 | agent-sdk-dev |
| `/revise-claude-md` | 更新 CLAUDE.md | claude-md-management |
| `/code-review` | 审查 PR | code-review |
| `/commit` | 创建 commit | commit-commands |
| `/commit-push-pr` | 提交+推送+PR | commit-commands |
| `/clean_gone` | 清理过期分支 | commit-commands |
| `/feature-dev` | 功能开发 | feature-dev |
| `/hookify` | 创建 hook 规则 | hookify |
| `/hookify-list` | 列出规则 | hookify |
| `/hookify-configure` | 配置规则 | hookify |
| `/hookify-help` | 帮助信息 | hookify |
| `/create-plugin` | 创建插件 | plugin-dev |
| `/review-pr` | PR 审查 | pr-review-toolkit |
| `/ralph-loop` | 启动循环 | ralph-loop |
| `/cancel-ralph` | 取消循环 | ralph-loop |

### Agent 速查表

| Agent | 插件 | 功能 |
|-------|------|------|
| `agent-sdk-verifier-py` | agent-sdk-dev | 验证 Python SDK 应用 |
| `agent-sdk-verifier-ts` | agent-sdk-dev | 验证 TypeScript SDK 应用 |
| `code-simplifier` | code-simplifier, pr-review-toolkit | 简化代码 |
| `code-explorer` | feature-dev | 分析现有代码 |
| `code-architect` | feature-dev | 设计架构 |
| `code-reviewer` | feature-dev, pr-review-toolkit | 代码审查 |
| `conversation-analyzer` | hookify | 分析对话 |
| `agent-creator` | plugin-dev | 创建 agent |
| `plugin-validator` | plugin-dev | 验证插件 |
| `skill-reviewer` | plugin-dev | 审查 skill |
| `comment-analyzer` | pr-review-toolkit | 注释分析 |
| `pr-test-analyzer` | pr-review-toolkit | 测试分析 |
| `silent-failure-hunter` | pr-review-toolkit | 失败检测 |
| `type-design-analyzer` | pr-review-toolkit | 类型分析 |

---

## 使用建议

### 开发工作流推荐

```
1. 启用 security-guidance (安全检查)
2. 启用 explanatory-output-style (学习模式)
3. 使用 /feature-dev 开始功能开发
4. 开发完成后使用 /review-pr 审查
5. 使用 /commit-push-pr 提交
```

### 代码质量保障

```
1. 启用 hookify 创建自定义规则
2. 使用 pr-review-toolkit 的多个 agent
3. 关注 silent-failure-hunter 的报告
```

### 学习新代码库

```
1. 启用 learning-output-style
2. 使用 code-explorer agent 分析
3. 使用 /revise-claude-md 更新文档
```

---

## 附录: 插件目录结构

```
plugins/
├── agent-sdk-dev/        # Agent SDK 开发
├── clangd-lsp/           # C/C++ LSP
├── claude-code-setup/    # 自动化推荐
├── claude-md-management/ # CLAUDE.md 管理
├── code-review/          # PR 审查
├── code-simplifier/      # 代码简化
├── commit-commands/      # Git 命令
├── csharp-lsp/           # C# LSP
├── example-plugin/       # 示例插件
├── explanatory-output-style/  # 教学模式
├── feature-dev/          # 功能开发
├── frontend-design/      # 前端设计
├── gopls-lsp/            # Go LSP
├── hookify/              # 自定义 hooks
├── jdtls-lsp/            # Java LSP
├── kotlin-lsp/           # Kotlin LSP
├── learning-output-style/     # 学习模式
├── lua-lsp/              # Lua LSP
├── math-olympiad/        # 数学竞赛
├── mcp-server-dev/       # MCP 开发
├── php-lsp/              # PHP LSP
├── playground/           # HTML playground
├── plugin-dev/           # 插件开发
├── pr-review-toolkit/    # PR 审查工具
├── pyright-lsp/          # Python LSP
├── ralph-loop/           # 循环迭代
├── ruby-lsp/             # Ruby LSP
├── rust-analyzer-lsp/    # Rust LSP
├── security-guidance/    # 安全提醒
├── session-report/       # 会话报告
├── skill-creator/        # Skill 创建
├── swift-lsp/            # Swift LSP
└── typescript-lsp/       # TypeScript LSP
```

---

*文档结束*
