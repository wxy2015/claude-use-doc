# Claude Code 插件文档更新指南

> 📅 最后更新: 2026-04-17  
> 🎯 目的: 指导未来插件文档的更新维护工作

---

## 📑 目录

- [快速开始](#快速开始)
- [数据源说明](#数据源说明)
- [更新步骤](#更新步骤)
- [插件分类标准](#插件分类标准)
- [并行 Agent 执行方案](#并行-agent-执行方案)
- [文档格式规范](#文档格式规范)
- [常见问题](#常见问题)
- [问题记录](#问题记录)

---

## 快速开始

### 核心数据源

```
📥 marketplace.json (完整插件目录)
https://raw.githubusercontent.com/anthropics/claude-plugins-official/main/.claude-plugin/marketplace.json
```

### 一键获取插件列表

```bash
# 下载并统计
curl -s "https://raw.githubusercontent.com/anthropics/claude-plugins-official/main/.claude-plugin/marketplace.json" | grep -c '"name":'

# 提取所有插件名称
curl -s "https://raw.githubusercontent.com/anthropics/claude-plugins-official/main/.claude-plugin/marketplace.json" | grep '"name":' | sed 's/.*"name": "\([^"]*\)".*/\1/' | sort
```

---

## 数据源说明

### 主要数据源

| 数据源 | 路径 | 插件数 | 说明 |
|--------|------|--------|------|
| **marketplace.json** | `.claude-plugin/marketplace.json` | **142** | 完整插件目录（主要数据源） |
| 本地内部插件 | `plugins/` 目录 | 32 | 官方维护插件 |
| 本地外部插件 | `external_plugins/` 目录 | 16 | 外部托管插件 |

### 插件来源类型

| source 类型 | 数量 | 示例 |
|-------------|------|------|
| `local` | 32 | `./plugins/*` 本地内部插件 |
| `local-external` | 16 | `./external_plugins/*` 本地外部插件 |
| `url` | 73 | `"url": "https://github.com/xxx/xxx.git"` |
| `git-subdir` | 20 | 外部仓库子目录 |
| `github` | 1 | `"repo": "xxx/xxx"` |

---

## 更新步骤

### 步骤 1: 获取完整插件列表

```bash
# 下载 marketplace.json
curl -s "https://raw.githubusercontent.com/anthropics/claude-plugins-official/main/.claude-plugin/marketplace.json" -o marketplace.json

# 统计插件数量
grep -c '"name":' marketplace.json

# 提取所有插件名称
grep '"name":' marketplace.json | sed 's/.*"name": "\([^"]*\)".*/\1/' | sort
```

### 步骤 2: 按分类整理

从 `marketplace.json` 提取以下字段：

| 字段 | 说明 |
|------|------|
| `name` | 插件名称 |
| `description` | 功能描述 |
| `category` | 分类标识 |
| `source` | 来源类型 |
| `author` | 作者信息 |
| `homepage` | 主页链接 |

### 步骤 3: 检查更新

```bash
# 查看本地插件目录
curl -s "https://github.com/anthropics/claude-plugins-official/tree/main/plugins"
curl -s "https://github.com/anthropics/claude-plugins-official/tree/main/external_plugins"

# 查看活动分支
curl -s "https://github.com/anthropics/claude-plugins-official/branches/active"

# 查看已合并 PR
curl -s "https://github.com/anthropics/claude-plugins-official/pulls?q=is%3Apr+is%3Amerged"
```

---

## 插件分类标准

| category | 中文名称 | 说明 |
|----------|----------|------|
| `development` | 核心开发工具 | SDK、框架、代码工具 |
| `productivity` | 项目管理与协作 | 项目管理、任务跟踪 |
| `database` | 数据库与存储 | 数据库管理、查询优化 |
| `deployment` | 云服务与部署 | 云服务、CI/CD、基础设施 |
| `security` | 安全与测试 | 安全扫描、漏洞检测 |
| `monitoring` | 监控与分析 | 日志、错误追踪、性能监控 |
| `testing` | 测试工具 | 测试框架、E2E测试 |
| `design` | 设计与前端 | 设计工具、UI/UX |
| `learning` | 学习工具 | 学习、教育 |
| `automation` | 自动化工具 | 自动化、浏览器控制 |

---

## 并行 Agent 执行方案

当需要批量更新插件文档时，使用并行 Agent 可显著提高效率。

### Agent 分配策略

| Agent | 负责分类 | 插件数 |
|-------|---------|--------|
| 核心开发工具专家 | development | ~35 |
| 数据库专家 | database | ~13 |
| 安全测试专家 | security, testing | ~10 |
| 监控分析专家 | monitoring | ~4 |
| 项目管理专家 | productivity | ~12 |
| 其他类专家 | 其他 | ~20 |

### Agent Prompt 模板

```markdown
你是{分类}插件文档完善专家。

**任务**: 完善插件的详细使用场景和案例demo

**需要完善的插件列表**:
1. plugin-name-1
2. plugin-name-2
...

**工作流程**:
1. 首先读取 OFFICIAL_PLUGINS_MANUAL.md 文件
2. 基于知识编写使用场景和使用案例
3. 如果 WebFetch 可用，可从官方 README 获取更多信息

**输出格式**（每个插件）:
### 插件名

**功能**: 一句话描述

**安装**:
\`\`\`bash
/plugin install 插件名@claude-plugins-official
\`\`\`

**使用场景**:
- 场景1
- 场景2

**使用案例**:
\`\`\`bash
# 案例1
...
\`\`\`

**配置选项**（如有）:
- 选项1: 说明
```

### 执行流程

```
┌─────────────────┐
│  启动并行 Agent  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  定期检查状态    │ ← stop_reason="end_turn"
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  合并文档        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  去重和审查      │
└─────────────────┘
```

### 已知问题和解决方案

| 问题 | 原因 | 解决方案 |
|------|------|---------|
| WebFetch 404 | README 路径不正确 | 使用 marketplace.json 获取元数据 |
| WebFetch 权限拒绝 | 外部网站限制 | 基于已有知识编写 |
| Agent 停滞 | 网络请求阻塞 | 重启 Agent，使用 bypassPermissions |
| 重复条目 | 多 Agent 编辑冲突 | 最后审查去重 |

---

## 文档格式规范

### 必需字段

| 字段 | 必需 | 说明 |
|------|:----:|------|
| **功能** | ✅ | 一句话描述插件用途 |
| **安装** | ✅ | 安装命令 |
| **使用场景** | ✅ | 3-5个典型场景 |
| **使用案例** | ✅ | 具体命令示例 |

### 可选字段

| 字段 | 说明 |
|------|------|
| **配置选项** | 环境变量、Token 等 |
| **命令列表** | 斜杠命令表格 |
| **MCP 工具** | MCP 服务工具列表 |
| **最佳实践** | 使用建议 |

### 文档结构

```
OFFICIAL_PLUGINS_MANUAL.md
├── 📋 目录
├── 🔧 插件安装与管理
├── 📊 插件分类概览
├── 📦 分类详细文档
│   ├── 核心开发工具
│   ├── Git与代码审查
│   ├── 数据库与存储
│   ├── 云服务与部署
│   ├── 安全与测试
│   ├── 监控与分析
│   ├── 项目管理与协作
│   ├── 消息通讯
│   ├── 设计与前端
│   ├── LSP语言服务
│   └── 其他
└── 📖 快速参考表
```

---

## 常见问题

<details>
<summary><b>Q: 为什么本地目录和 marketplace.json 数量不一致？</b></summary>

**A**: marketplace.json 包含了外部托管的插件（通过 `source.url` 链接），这些插件不在本地 `plugins/` 或 `external_plugins/` 目录中。

</details>

<details>
<summary><b>Q: 如何判断插件是否为官方维护？</b></summary>

**A**: 查看 `author` 字段：
- `author.name: "Anthropic"` → 官方维护
- 无 author 字段或第三方名称 → 社区/第三方维护

</details>

<details>
<summary><b>Q: 插件版本如何获取？</b></summary>

**A**: 部分插件有 `version` 字段，或者通过 `source.sha` 指向特定 commit。

</details>

---

## 问题记录

### 问题1: 插件数量统计错误

| 项目 | 内容 |
|------|------|
| **错误现象** | 最初统计 47 个，实际应为 143 个 |
| **错误原因** | 只查看了本地目录，未获取 marketplace.json |
| **解决方案** | 必须从 marketplace.json 获取完整列表 |

---

## 本次更新统计 (2026-04-17)

| 指标 | 数值 |
|------|------|
| 原始行数 | 1,416 行 |
| 最终行数 | 4,423 行 |
| 增长率 | 212% |
| 详细文档插件 | 106 个 |
| 并行 Agent | 6 个 |
| 执行时间 | ~15 分钟 |

---

## 相关链接

| 资源 | 链接 |
|------|------|
| 官方仓库 | https://github.com/anthropics/claude-plugins-official |
| marketplace.json | [下载链接](https://raw.githubusercontent.com/anthropics/claude-plugins-official/main/.claude-plugin/marketplace.json) |
| 官方文档 | https://code.claude.com/docs/en/plugins |
| 插件提交 | https://clau.de/plugin-directory-submission |

---

*此文档用于指导未来更新，请保持同步*
