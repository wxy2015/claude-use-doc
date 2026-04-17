# Claude Code 官方插件完整手册

> 📅 更新时间: 2026-04-17  
> 📦 插件来源: claude-plugins-official 市场  
> 🔢 插件总数: **143 个** | 详细文档: **106 个**

---

## 📑 目录

| 编号 | 分类 | 插件数 |
|:----:|------|:------:|
| 1 | [🛠️ 插件安装与管理](#🛠️-插件安装与管理) | - |
| 2 | [📊 插件分类概览](#📊-插件分类概览) | - |
| 3 | [🔧 核心开发工具插件](#🔧-核心开发工具插件) | 36 |
| 4 | [🔀 Git与代码审查插件](#🔀-git与代码审查插件) | 7 |
| 5 | [💾 数据库与存储插件](#💾-数据库与存储插件) | 13 |
| 6 | [☁️ 云服务与部署插件](#☁️-云服务与部署插件) | 6 |
| 7 | [🔒 安全与测试插件](#🔒-安全与测试插件) | 10 |
| 8 | [📈 监控与分析插件](#📈-监控与分析插件) | 4 |
| 9 | [📋 项目管理与协作插件](#📋-项目管理与协作插件) | 12 |
| 10 | [💬 消息通讯插件](#💬-消息通讯插件) | 4 |
| 11 | [🎨 设计与前端插件](#🎨-设计与前端插件) | 3 |
| 12 | [🖥️ LSP语言服务插件](#🖥️-lsp语言服务插件) | 13 |
| 13 | [📦 其他插件](#📦-其他插件) | 20+ |
| 14 | [📖 快速参考表](#📖-快速参考表) | - |

---

## 🛠️ 插件安装与管理

### 🚀 快速安装

```bash
# 安装插件
/plugin install {plugin-name}@claude-plugins-official

# 浏览插件市场
/plugin > Discover

# 启用已安装插件
/plugin {plugin-name}
```

### 📋 管理命令

```bash
/plugin list              # 列出已安装插件
/plugin disable {name}    # 禁用插件
/plugin uninstall {name}  # 卸载插件
/plugin update {name}     # 更新插件
/reload-plugins           # 重载所有插件
```

### ⚠️ 安全提示

> 安装前请务必信任该插件。Anthropic 不控制插件中包含的 MCP 服务器、文件或其他软件，无法验证它们是否能按预期工作或是否会发生变化。

---

## 📊 插件分类概览

| 分类 | 数量 | 说明 |
|------|:----:|------|
| 🔧 核心开发工具 | 36 | SDK、框架、代码工具 |
| 🔀 Git与代码审查 | 7 | 提交、PR、代码审查 |
| 💾 数据库与存储 | 13 | 数据库管理、查询优化 |
| ☁️ 云服务与部署 | 6 | 云服务、CI/CD、基础设施 |
| 🔒 安全与测试 | 10 | 安全扫描、漏洞检测、测试 |
| 📊 监控与分析 | 4 | 日志、错误追踪、性能监控 |
| 📋 项目管理与协作 | 12 | 项目管理、任务跟踪 |
| 💬 消息通讯 | 4 | Slack、Discord、Telegram |
| 🎨 设计与前端 | 3 | UI/UX、Figma集成 |
| 🖥️ LSP语言服务 | 13 | 代码智能补全、类型检查 |
| 📦 其他 | 20+ | 学习、自动化、集成工具 |

---

## 🔧 核心开发工具插件

### hookify - 自定义 Hooks 创建工具

**功能**: 通过分析对话模式或明确指令创建自定义 hooks，防止不想要的行为

**安装**:
```bash
/plugin install hookify@claude-plugins-official
```

**触发方式**: 自动 (PreToolUse, PostToolUse, Stop, UserPromptSubmit hooks)

**命令列表**:
| 命令 | 功能 |
|------|------|
| `/hookify` | 分析对话创建规则 |
| `/hookify "规则描述"` | 直接创建指定规则 |
| `/hookify:list` | 列出所有规则 |
| `/hookify:configure` | 交互式配置规则 |

**配置文件位置**: `.claude/hookify.{规则名}.local.md`

**使用场景**:
1. 阻止危险命令（如 `rm -rf`）
2. 警告调试代码（如 `console.log`）
3. 强制运行测试后才能停止
4. 防止提交敏感信息

**使用案例**:

```markdown
<!-- 案例1: 阻止危险命令 -->
---
name: block-destructive-ops
enabled: true
event: bash
pattern: rm\s+-rf|dd\s+if=|mkfs|format
action: block
---

🛑 **检测到危险操作！**

此命令可能导致数据丢失，操作已被阻止。
请验证路径并使用更安全的方式。
```

```markdown
<!-- 案例2: 警告调试代码 -->
---
name: warn-debug-code
enabled: true
event: file
pattern: console\.log\(|debugger;|print\(
action: warn
---

🐛 **检测到调试代码**

提交前请记得删除调试语句。
```

```markdown
<!-- 案例3: 停止前要求运行测试 -->
---
name: require-tests-run
enabled: true
event: stop
action: block
conditions:
  - field: transcript
    operator: not_contains
    pattern: npm test|pytest|cargo test
---

**未检测到测试运行！**

停止前请运行测试以验证更改正常工作。
```

**最佳实践**:
- 保持模式简单，避免复杂正则
- 使用特定事件类型而非 "all"
- 限制活动规则数量以提高性能

---

### feature-dev - 功能开发工作流

**功能**: 系统化的7阶段功能开发工作流，包含专业 agent

**安装**:
```bash
/plugin install feature-dev@claude-plugins-official
```

**命令**: `/feature-dev [功能描述]`

**Agent 列表**:
| Agent | 模型 | 功能 |
|-------|------|------|
| `code-explorer` | Sonnet | 深度分析现有代码库特征 |
| `code-architect` | Sonnet | 设计功能架构和实现蓝图 |
| `code-reviewer` | Sonnet | 审查代码缺陷、质量问题 |

**七阶段工作流**:
| 阶段 | 名称 | 目标 |
|------|------|------|
| 1 | Discovery | 理解需求，澄清模糊点 |
| 2 | Codebase Exploration | 启动多个 code-explorer 分析现有代码 |
| 3 | Clarifying Questions | 识别未明确事项并等待回答 |
| 4 | Architecture Design | 设计多个实现方案供选择 |
| 5 | Implementation | 获得明确批准后开始编码 |
| 6 | Quality Review | 启动 code-reviewer 并行审查 |
| 7 | Summary | 记录完成内容和建议后续步骤 |

**使用场景**:
- ✅ 新功能涉及多个文件
- ✅ 需要架构决策的功能
- ✅ 与现有代码的复杂集成
- ✅ 需求尚不明确的功能
- ❌ 单行 bug 修复
- ❌ 简单琐碎的改动

**使用案例**:

```bash
# 示例1: 添加用户认证
/feature-dev Add user authentication with OAuth

# 示例2: 添加缓存功能（交互式）
/feature-dev
# 系统会询问：
# - 需要缓存什么？(API响应、计算值等)
# - 性能要求是什么？
# - 有偏好的缓存方案吗？

# 示例3: 手动调用 agent
"Launch code-explorer to trace how authentication works"
"Launch code-architect to design the caching layer"
"Launch code-reviewer to check my recent changes"
```

**最佳实践**:
1. 复杂功能使用完整七阶段工作流
2. 深思熟虑回答澄清问题
3. 审慎选择架构方案
4. 不跳过代码审查阶段
5. 阅读第二阶段识别的关键文件

---

### plugin-dev - 插件开发工具包

**功能**: 开发 Claude Code 插件的全面工具包

**安装**:
```bash
/plugin install plugin-dev@claude-plugins-official
```

**命令**: `/plugin-dev:create-plugin`

**包含技能**:
| 技能 | 说明 |
|------|------|
| hook-development | 高级钩子 API 与事件驱动自动化 |
| mcp-integration | MCP 服务器集成 |
| plugin-structure | 插件组织与清单配置 |
| plugin-settings | 配置模式 |
| command-development | 创建斜杠命令 |
| agent-development | 创建自主代理 |
| skill-development | 创建渐进式展示技能 |

**8阶段开发流程**:
1. Discovery - 理解插件目的和需求
2. Component Planning - 确定所需的技能、命令、代理、钩子、MCP
3. Detailed Design - 明确每个组件并解决歧义
4. Structure Creation - 设置目录和清单
5. Component Implementation - 使用 AI 辅助代理创建每个组件
6. Validation - 运行插件验证器
7. Testing - 验证插件运行
8. Documentation - 完成 README 并准备分发

**使用案例**:

```bash
# 创建新插件
/plugin-dev:create-plugin

# 创建特定类型插件
/plugin-dev:create-plugin 一个用于管理数据库迁移的插件
```

**技能触发短语**:
- "create a hook" → hook-development
- "add MCP server" → mcp-integration
- "plugin structure" → plugin-structure
- "create a slash command" → command-development
- "create an agent" → agent-development
- "create a skill" → skill-development

---

### mcp-server-dev - MCP 服务器开发

**功能**: 设计和构建 MCP 服务器的技能

**安装**:
```bash
/plugin install mcp-server-dev@claude-plugins-official
```

**命令**: `/mcp-server-dev:build-mcp-server`

**包含技能**:
| 技能 | 说明 |
|------|------|
| build-mcp-server | 入口点，分析场景、选择部署模型 |
| build-mcp-app | 添加交互式 UI 小部件 |
| build-mcpb | 打包本地 stdio 服务器 |

**部署模型选择**:
| 模型 | 适用场景 |
|------|----------|
| 远程流式 HTTP | 封装云 API，默认推荐 |
| MCP 应用 | 需要聊天内 UI 交互 |
| MCPB 打包 | 需要访问本地机器，无需安装运行时 |
| 本地 stdio | 原型开发 |

**使用案例**:

```bash
# 启动 MCP 服务器开发
"帮我构建一个 MCP 服务器"

# 系统会询问：
# - 连接目标是什么？
# - 谁会使用它？
# - 操作表面有多大？
# - 是否需要聊天内 UI？
```

---

### superpowers - 软件开发方法论

**功能**: 完整的软件开发方法论，专为编程代理设计

**安装**:
```bash
/plugin install superpowers@claude-plugins-official
```

**核心工作流程**:
1. **brainstorming** - 编写代码前激活，通过提问完善想法
2. **using-git-worktrees** - 设计批准后创建隔离工作空间
3. **writing-plans** - 将工作分解为2-5分钟的小任务
4. **subagent-driven-development** - 子代理驱动开发，两阶段审查
5. **test-driven-development** - 强制红/绿/重构循环
6. **requesting-code-review** - 任务间代码审查
7. **finishing-a-development-branch** - 完成后验证测试并提供选项

**技能库**:

**测试**:
- test-driven-development - 红绿重构循环

**调试**:
- systematic-debugging - 4阶段根因分析
- verification-before-completion - 验证修复

**协作**:
- brainstorming、writing-plans、executing-plans
- requesting-code-review、receiving-code-review
- using-git-worktrees、finishing-a-development-branch

**元技能**:
- writing-skills、using-superpowers

**设计理念**:
- 测试驱动开发 - 先写测试
- 系统化方法 - 流程优先于猜测
- 降低复杂度 - 简洁为首要目标
- 证据优先 - 验证后再宣布成功

**使用场景**: 长时间自主工作，结构化开发流程

---

### 📦 其他开发工具插件

---

#### agent-sdk-dev - Claude Agent SDK 开发工具包

**功能**: 构建基于 Claude Agent SDK 应用的完整开发工具包

**安装**:
```bash
/plugin install agent-sdk-dev@claude-plugins-official
```

**使用场景**:
- 构建自定义 AI Agent 应用
- 开发多 Agent 协作系统
- 实现 AI Agent 与外部工具集成
- 创建企业级 AI 助手

**使用案例**:
```bash
# 案例1: 创建基础 Agent 应用
"使用 Agent SDK 创建一个能够回答产品问题的客服 Agent"

# 案例2: 多 Agent 系统
"构建一个包含研究 Agent 和写作 Agent 的内容创作系统"

# 案例3: 工具集成
"为 Agent 添加搜索和数据库查询能力"

# 案例4: 企业应用
"开发一个能够处理订单、查询库存的电商客服 Agent"
```

---

#### aws-amplify - AWS Amplify Gen 2 开发

**功能**: AWS Amplify Gen 2 全栈 Serverless 应用开发工具

**安装**:
```bash
/plugin install aws-amplify@claude-plugins-official
```

**使用场景**:
- 全栈 Serverless Web 应用开发
- React/Next.js/Vue 等前端项目后端集成
- 用户认证与授权系统
- 实时数据同步和 GraphQL API

**使用案例**:
```bash
# 案例1: 初始化 Amplify 项目
"使用 Amplify Gen 2 初始化一个 Next.js 项目"

# 案例2: 添加认证
"配置 Cognito 用户池，支持邮箱登录和社交登录"

# 案例3: 创建 API
"设计一个 GraphQL API 用于博客系统，包含文章和评论"

# 案例4: 文件存储
"添加 S3 存储用于用户上传头像和附件"

# 案例5: 部署
"配置 Amplify 托管和 CI/CD 管道"
```

**配置选项**:
- 支持多种认证方式（邮箱、手机、社交登录）
- GraphQL 实时订阅
- 多环境管理

---

#### aws-serverless - AWS Serverless 开发

**功能**: AWS Lambda、API Gateway、DynamoDB 等 Serverless 服务开发

**安装**:
```bash
/plugin install aws-serverless@claude-plugins-official
```

**使用场景**:
- 微服务架构开发
- 事件驱动的应用系统
- API 后端服务
- 数据处理管道

**使用案例**:
```bash
# 案例1: 创建 Lambda 函数
"创建一个处理图片上传的 Lambda 函数，触发 S3 事件"

# 案例2: API Gateway 配置
"设计 REST API，包含用户 CRUD 操作"

# 案例3: DynamoDB 数据模型
"设计电商系统的 DynamoDB 表结构，支持订单和商品查询"

# 案例4: Step Functions 工作流
"创建订单处理工作流，包含支付、库存、通知步骤"

# 案例5: 事件驱动架构
"配置 EventBridge 规则，实现服务间解耦通信"
```

---

#### azure-skills - Azure 云资源管理

**功能**: Azure 云平台资源管理、部署和配置技能

**安装**:
```bash
/plugin install azure-skills@claude-plugins-official
```

**使用场景**:
- Azure 基础设施管理
- Azure Functions 开发
- Azure Container Apps 部署
- Azure 数据服务集成

**使用案例**:
```bash
# 案例1: 资源组管理
"创建生产环境的资源组和相关资源配置"

# 案例2: Azure Functions
"开发一个 HTTP 触发的 Azure Function，处理表单提交"

# 案例3: 容器应用
"部署一个 Node.js 应用到 Azure Container Apps"

# 案例4: 数据库管理
"配置 Azure SQL Database 并设置连接字符串"

# 案例5: 监控告警
"设置 Application Insights 监控和告警规则"
```

---

#### base44 - Base44 全栈应用开发

**功能**: 快速构建全栈应用的低代码平台技能

**安装**:
```bash
/plugin install base44@claude-plugins-official
```

**使用场景**:
- 快速原型验证
- 内部工具开发
- MVP 产品构建
- 业务流程自动化

**使用案例**:
```bash
# 案例1: 创建管理后台
"构建一个客户管理后台，包含列表、详情、编辑功能"

# 案例2: 数据看板
"创建销售数据看板，展示实时统计图表"

# 案例3: 工作流应用
"设计一个请假审批流程应用"

# 案例4: 集成外部服务
"连接 Slack 和 Google Sheets 实现自动化报告"
```

---

#### chrome-devtools-mcp - Chrome DevTools 协议访问

**功能**: 通过 MCP 协议访问 Chrome DevTools，实现性能分析和浏览器自动化

**安装**:
```bash
/plugin install chrome-devtools-mcp@claude-plugins-official
```

**使用场景**:
- 网页性能分析
- 前端调试和诊断
- 浏览器自动化测试
- 页面行为监控

**使用案例**:
```bash
# 案例1: 性能分析
"分析 https://example.com 的页面加载性能，找出瓶颈"

# 案例2: 网络请求监控
"监控页面的 API 请求，检查响应时间和数据"

# 案例3: 自动化测试
"自动化填写表单并提交，验证流程是否正常"

# 案例4: 控制台调试
"在页面中执行 JavaScript，获取 DOM 结构和状态"

# 案例5: 截图和录屏
"捕获页面截图，记录用户操作过程"
```

---

#### context7 - 文档查询 MCP

**功能**: 获取编程库和框架的最新文档，提供准确的 API 参考

**安装**:
```bash
/plugin install context7@claude-plugins-official
```

**使用场景**:
- 查询最新的库文档
- 获取 API 使用示例
- 了解框架最佳实践
- 解决版本兼容性问题

**使用案例**:
```bash
# 案例1: React 文档查询
"查询 React 18 的 useEffect 最佳实践"

# 案例2: Next.js 文档
"获取 Next.js App Router 的路由配置方法"

# 案例3: 数据库 ORM
"查询 Prisma 的关系查询语法"

# 案例4: 云服务 SDK
"获取 AWS SDK for JavaScript v3 的 S3 上传示例"

# 案例5: 框架升级
"对比 Vue 2 和 Vue 3 的 Composition API 差异"
```

---

#### expo - React Native Expo 开发

**功能**: 使用 Expo 框架开发跨平台移动应用

**安装**:
```bash
/plugin install expo@claude-plugins-official
```

**使用场景**:
- iOS/Android 跨平台应用开发
- 快速原型和 MVP 开发
- 原生模块集成
- OTA 更新和发布

**使用案例**:
```bash
# 案例1: 创建项目
"使用 Expo 创建一个 TypeScript 移动应用项目"

# 案例2: 导航配置
"配置 React Navigation，实现底部 Tab 和堆栈导航"

# 案例3: 原生功能
"集成相机、位置和推送通知功能"

# 案例4: UI 组件
"设计一个包含列表和详情页面的电商应用界面"

# 案例5: 发布应用
"配置 EAS Build 和 Submit，发布到 App Store"
```

---

#### huggingface-skills - Hugging Face 模型开发

**功能**: Hugging Face 平台模型训练、评估和部署技能

**安装**:
```bash
/plugin install huggingface-skills@claude-plugins-official
```

**使用场景**:
- 预训练模型微调
- 模型评估和对比
- 模型部署和推理
- 数据集处理

**使用案例**:
```bash
# 案例1: 模型微调
"使用 LoRA 微调 Llama 模型用于特定领域问答"

# 案例2: 模型推理
"加载 BERT 模型进行文本分类推理"

# 案例3: 数据集处理
"预处理 Hugging Face 数据集用于训练"

# 案例4: 模型评估
"评估文本生成模型的 BLEU 和 ROUGE 分数"

# 案例5: 模型上传
"将训练好的模型上传到 Hugging Face Hub"
```

---

#### laravel-boost - Laravel 开发工具包

**功能**: PHP/Laravel 框架开发加速工具

**安装**:
```bash
/plugin install laravel-boost@claude-plugins-official
```

**使用场景**:
- Laravel 应用快速开发
- Eloquent ORM 模型设计
- API 路由和控制器
- 队列和任务调度

**使用案例**:
```bash
# 案例1: 创建模型
"创建 User 和 Post 模型，定义一对多关系"

# 案例2: API 开发
"设计 RESTful API，包含用户认证和资源路由"

# 案例3: 数据库迁移
"编写迁移文件，创建订单表和索引"

# 案例4: 队列任务
"配置 Redis 队列，处理邮件发送任务"

# 案例5: 测试编写
"为控制器编写 Feature Test 和 Unit Test"
```

---

#### microsoft-docs - Microsoft 官方文档

**功能**: 访问 Microsoft 官方文档，获取 Azure、.NET、Office 开发指南

**安装**:
```bash
/plugin install microsoft-docs@claude-plugins-official
```

**使用场景**:
- Azure 服务开发
- .NET/C# 应用开发
- Microsoft 365 集成
- Power Platform 开发

**使用案例**:
```bash
# 案例1: Azure 服务
"查询 Azure Functions 的触发器配置方式"

# 案例2: .NET 开发
"获取 ASP.NET Core 的依赖注入最佳实践"

# 案例3: Microsoft Graph
"使用 Microsoft Graph API 获取用户日历"

# 案例4: 认证配置
"配置 Azure AD 应用注册和权限"

# 案例5: Blazor 开发
"查询 Blazor Server 的组件生命周期"
```

---

#### mintlify - 文档站点构建

**功能**: 构建美观的 API 文档和技术文档站点

**安装**:
```bash
/plugin install mintlify@claude-plugins-official
```

**使用场景**:
- API 文档编写
- 技术文档站点
- 开发者门户
- 产品使用指南

**使用案例**:
```bash
# 案例1: 初始化文档
"创建一个 Mintlify 文档项目，配置导航和搜索"

# 案例2: API 参考
"编写 REST API 文档，包含请求示例和响应格式"

# 案例3: 交互式组件
"添加 API Playground，支持在线测试接口"

# 案例4: 版本管理
"配置多版本文档，支持 API 版本切换"

# 案例5: 部署
"将文档部署到 Mintlify 托管平台"
```

---

#### netlify-skills - Netlify 平台技能

**功能**: Netlify 平台部署、配置和优化技能

**安装**:
```bash
/plugin install netlify-skills@claude-plugins-official
```

**使用场景**:
- 静态站点部署
- JAMstack 应用开发
- Serverless 函数
- 表单处理和分析

**使用案例**:
```bash
# 案例1: 部署站点
"部署 Next.js 静态站点到 Netlify"

# 案例2: 配置域名
"配置自定义域名和 SSL 证书"

# 案例3: Netlify Functions
"创建一个处理表单提交的 Netlify Function"

# 案例4: 重定向规则
"配置 netlify.toml 重定向和代理规则"

# 案例5: 环境变量
"设置生产环境的 API 密钥和配置变量"
```

---

#### playground - 交互式 HTML Playground

**功能**: 在对话中快速预览和验证 HTML/CSS/JS 代码

**安装**:
```bash
/plugin install playground@claude-plugins-official
```

**使用场景**:
- 快速原型验证
- 前端代码演示
- 学习和实验
- 代码片段分享

**使用案例**:
```bash
# 案例1: 组件原型
"创建一个响应式卡片组件并在 Playground 中预览"

# 案例2: CSS 实验
"测试 CSS Grid 和 Flexbox 布局效果"

# 案例3: 动画效果
"实现一个按钮悬停动画并预览"

# 案例4: 表单验证
"编写 JavaScript 表单验证逻辑并测试"

# 案例5: 快速演示
"生成一个简单的 HTML 页面展示产品信息"
```

---

#### postman - API 生命周期管理

**功能**: Postman API 开发、测试和文档管理集成

**安装**:
```bash
/plugin install postman@claude-plugins-official
```

**使用场景**:
- API 测试和调试
- 集合管理
- 环境配置
- 自动化测试

**使用案例**:
```bash
# 案例1: 创建集合
"为用户管理 API 创建 Postman 集合"

# 案例2: 环境变量
"配置开发、测试、生产三套环境变量"

# 案例3: 测试脚本
"编写 Pre-request 和 Tests 脚本进行自动化测试"

# 案例4: Mock 服务
"创建 Mock Server 用于前端开发"

# 案例5: 文档生成
"从集合生成 API 文档并发布"
```

---

#### pydantic-ai - Pydantic AI 开发

**功能**: 使用 Pydantic AI 构建结构化 AI 应用

**安装**:
```bash
/plugin install pydantic-ai@claude-plugins-official
```

**使用场景**:
- 结构化 LLM 输出
- AI Agent 开发
- 数据验证和处理
- 类型安全的 AI 应用

**使用案例**:
```bash
# 案例1: 结构化输出
"定义 Pydantic 模型，让 LLM 返回结构化的产品信息"

# 案例2: Agent 开发
"构建一个能够调用工具的 Pydantic AI Agent"

# 案例3: 数据提取
"从非结构化文本中提取结构化数据"

# 案例4: 流式响应
"实现流式输出并实时验证数据结构"

# 案例5: 多模型支持
"配置支持 OpenAI、Anthropic 等多模型的 Agent"
```

---

#### qodo-skills - Qodo 开发技能

**功能**: 软件开发工作流优化和代码质量提升技能

**安装**:
```bash
/plugin install qodo-skills@claude-plugins-official
```

**使用场景**:
- 代码生成和补全
- 测试用例生成
- 代码审查和优化
- 文档自动生成

**使用案例**:
```bash
# 案例1: 生成代码
"根据需求描述生成用户认证模块代码"

# 案例2: 生成测试
"为订单服务生成单元测试用例"

# 案例3: 代码审查
"审查当前代码，提出优化建议"

# 案例4: 文档生成
"为 API 接口生成详细的文档注释"

# 案例5: 重构建议
"分析代码复杂度并提供重构方案"
```

---

#### sagemaker-ai - AWS SageMaker AI

**功能**: AWS SageMaker 机器学习平台开发技能

**安装**:
```bash
/plugin install sagemaker-ai@claude-plugins-official
```

**使用场景**:
- 模型训练和调优
- 模型部署和推理
- 数据标注和处理
- MLOps 流程

**使用案例**:
```bash
# 案例1: 训练任务
"配置 SageMaker 训练任务，使用 GPU 实例训练模型"

# 案例2: 模型部署
"将训练好的模型部署为实时推理端点"

# 案例3: 超参调优
"配置超参数调优任务，自动搜索最优参数"

# 案例4: 数据处理
"使用 Processing Job 进行数据预处理"

# 案例5: Pipeline 构建
"创建 SageMaker Pipeline 实现自动化 ML 工作流"
```

---

#### sanity - Sanity 内容平台

**功能**: Sanity CMS 内容管理和无头 CMS 开发

**安装**:
```bash
/plugin install sanity@claude-plugins-official
```

**使用场景**:
- 无头 CMS 搭建
- 内容模型设计
- 实时协作编辑
- 多渠道内容发布

**使用案例**:
```bash
# 案例1: 创建项目
"初始化一个 Sanity 项目用于博客系统"

# 案例2: Schema 设计
"设计文章、作者、分类的内容模型 Schema"

# 案例3: GROQ 查询
"编写 GROQ 查询获取最新文章列表"

# 案例4: 图像处理
"配置图像处理规则，实现自动裁剪和优化"

# 案例5: 前端集成
"在 Next.js 中集成 Sanity，实现数据获取"
```

---

#### shopify - Shopify 开发者工具

**功能**: Shopify 电商平台开发工具集

**安装**:
```bash
/plugin install shopify@claude-plugins-official
```

**使用场景**:
- Shopify 应用开发
- 主题定制
- Storefront API 集成
- 订单和产品管理

**使用案例**:
```bash
# 案例1: 创建应用
"创建一个 Shopify App，配置 OAuth 认证"

# 案例2: 产品管理
"使用 Admin API 批量导入产品数据"

# 案例3: 主题开发
"自定义 Shopify 主题，添加产品推荐模块"

# 案例4: 订单处理
"创建 Webhook 接收订单创建事件"

# 案例5: Storefront API
"使用 GraphQL 查询商品数据用于前端展示"
```

---

#### shopify-ai-toolkit - Shopify AI 工具包

**功能**: Shopify 平台 AI 功能开发工具

**安装**:
```bash
/plugin install shopify-ai-toolkit@claude-plugins-official
```

**使用场景**:
- AI 驱动的商品推荐
- 智能客服集成
- 商品描述生成
- 图像识别应用

**使用案例**:
```bash
# 案例1: 商品推荐
"开发基于用户行为的个性化推荐系统"

# 案例2: 智能客服
"集成 AI 客服机器人处理常见问题"

# 案例3: 内容生成
"批量生成商品描述和 SEO 元数据"

# 案例4: 图像处理
"自动识别和标记商品图片属性"

# 案例5: 营销自动化
"创建 AI 驱动的营销邮件内容"
```

---

#### sourcegraph - 代码库搜索

**功能**: 大型代码库智能搜索和导航

**安装**:
```bash
/plugin install sourcegraph@claude-plugins-official
```

**使用场景**:
- 跨仓库代码搜索
- 符号定义查找
- 代码引用追踪
- 代码模式分析

**使用案例**:
```bash
# 案例1: 搜索代码
"搜索所有仓库中使用特定 API 的代码"

# 案例2: 查找定义
"查找某个函数的定义和实现"

# 案例3: 追踪引用
"追踪一个函数在哪些地方被调用"

# 案例4: 代码模式
"搜索所有存在潜在问题的代码模式"

# 案例5: 跨仓库重构
"分析需要修改的代码范围，准备重构"
```

---

#### stripe - Stripe 支付集成

**功能**: Stripe 支付平台集成开发

**安装**:
```bash
/plugin install stripe@claude-plugins-official
```

**使用场景**:
- 支付流程集成
- 订阅系统开发
- 发票管理
- Webhook 处理

**使用案例**:
```bash
# 案例1: 支付集成
"集成 Stripe Checkout 实现一次性支付"

# 案例2: 订阅系统
"创建订阅计划和周期性计费"

# 案例3: 客户管理
"实现客户门户，管理支付方式和发票"

# 案例4: Webhook
"配置 Webhook 处理支付成功和失败事件"

# 案例5: 退款处理
"实现订单退款和部分退款功能"
```

---

#### sumup - SumUp 支付集成

**功能**: SumUp POS 和支付系统集成

**安装**:
```bash
/plugin install sumup@claude-plugins-official
```

**使用场景**:
- POS 应用开发
- 线下支付集成
- 交易记录管理
- 商户系统集成

**使用案例**:
```bash
# 案例1: POS 集成
"集成 SumUp 读卡器实现线下支付"

# 案例2: 交易查询
"查询商户的交易历史和统计"

# 案例3: 退款处理
"实现交易退款功能"

# 案例4: 收据生成
"生成和发送电子收据"

# 案例5: 多商户管理
"管理多个商户账户和权限"
```

---

#### terraform - 基础设施即代码

**功能**: Terraform IaC 开发和云资源管理

**安装**:
```bash
/plugin install terraform@claude-plugins-official
```

**使用场景**:
- 云基础设施管理
- 多云资源编排
- 环境一致性管理
- GitOps 工作流

**使用案例**:
```bash
# 案例1: 资源定义
"编写 Terraform 配置创建 VPC 和 EC2 实例"

# 案例2: 模块封装
"创建可复用的 Terraform 模块"

# 案例3: 状态管理
"配置远程状态存储和锁定"

# 案例4: 环境管理
"使用 Workspaces 管理多环境配置"

# 案例5: CI/CD 集成
"在 GitHub Actions 中运行 Terraform Plan 和 Apply"
```

---

#### ui5 - SAPUI5/OpenUI5 开发

**功能**: SAP UI5 框架企业级前端开发

**安装**:
```bash
/plugin install ui5@claude-plugins-official
```

**使用场景**:
- SAP Fiori 应用开发
- 企业级 Web 应用
- SAP 系统集成
- 响应式 UI 开发

**使用案例**:
```bash
# 案例1: 创建应用
"创建一个 SAP Fiori Elements 应用"

# 案例2: 数据绑定
"实现 OData 服务绑定和双向数据流"

# 案例3: 自定义控件
"开发自定义 UI5 控件组件"

# 案例4: 国际化
"配置多语言支持和资源管理"

# 案例5: 测试自动化
"编写 OPA5 端到端测试用例"
```

---

#### wix - Wix 站点开发

**功能**: Wix 平台网站构建和开发

**安装**:
```bash
/plugin install wix@claude-plugins-official
```

**使用场景**:
- Wix 网站定制
- Velo 开发
- 数据库集成
- 第三方服务集成

**使用案例**:
```bash
# 案例1: 网站定制
"使用 Velo 添加自定义功能到 Wix 网站"

# 案例2: 数据库操作
"配置 Wix Data Collections 并实现 CRUD 操作"

# 案例3: 表单处理
"创建自定义表单并处理提交数据"

# 案例4: API 集成
"集成第三方 API 获取和展示数据"

# 案例5: 会员系统
"自定义会员注册和登录流程"
```

---

#### zoom-plugin - Zoom 集成开发

**功能**: Zoom 视频会议平台集成开发

**安装**:
```bash
/plugin install zoom-plugin@claude-plugins-official
```

**使用场景**:
- 会议调度和管理
- 视频会议集成
- 录制管理
- 用户管理

**使用案例**:
```bash
# 案例1: 创建会议
"使用 Zoom API 创建即时会议"

# 案例2: 会议管理
"获取会议列表和参与者信息"

# 案例3: 录制管理
"获取会议录制并生成分享链接"

# 案例4: Webhook 集成
"配置 Webhook 接收会议事件通知"

# 案例5: OAuth 集成
"实现用户授权登录获取访问令牌"
```

---

## 🔀 Git与代码审查插件

### commit-commands - Git 提交工作流

**功能**: 通过斜杠命令自动化常见的 git 操作

**安装**:
```bash
/plugin install commit-commands@claude-plugins-official
```

**命令列表**:
| 命令 | 功能 |
|------|------|
| `/commit` | 自动分析 git 状态，生成符合风格的提交信息 |
| `/commit-push-pr` | 一键完成提交、推送和创建 PR |
| `/clean_gone` | 清理远程已删除的本地分支 |

**使用场景**:
- 快速提交代码
- 一键三连（提交+推送+PR）
- 维护分支整洁

**使用案例**:

```bash
# 快速提交工作流
# 编写代码
/commit
# 继续开发

# 功能分支工作流
/commit  # 首次提交
# 更多更改
/commit  # 第二次提交
# 准备创建 PR
/commit-push-pr

# 维护工作流
/clean_gone  # 多个 PR 合并后清理
```

**主要特点**:
- 自动生成符合仓库风格的提交消息
- 遵循 conventional commit 规范
- 避免提交敏感文件（.env、credentials.json）
- PR 描述包含摘要、测试计划清单

**要求**:
- `/commit-push-pr` 需要 GitHub CLI (`gh`) 已安装并认证

---

### code-review - 自动化 PR 代码审查

**功能**: 使用多个专业 agent 进行 PR 代码审查

**安装**:
```bash
/plugin install code-review@claude-plugins-official
```

**命令**: `/code-review`

**审查流程**:
1. 检查 PR 是否符合审查条件
2. 查找相关 CLAUDE.md 文件
3. 启动 5 个并行 agent 审查
4. 置信度评分 (0-100)
5. 只报告高分问题 (≥80)

**并行审查维度**:
- CLAUDE.md 合规性
- 明显 bug 扫描
- Git 历史上下文
- 相关 PR 评论
- 代码注释合规

---

### pr-review-toolkit - PR 审查工具集

**功能**: 全面的 PR 审查 agents

**安装**:
```bash
/plugin install pr-review-toolkit@claude-plugins-official
```

**命令**: `/review-pr [审查方面]`

**Agents**:
| Agent | 审查重点 |
|-------|---------|
| comment-analyzer | 代码注释准确性和可维护性 |
| pr-test-analyzer | 测试覆盖率和测试质量 |
| silent-failure-hunter | 错误处理和静默失败 |
| type-design-analyzer | 类型设计和不变式 |
| code-reviewer | 通用代码审查 |
| code-simplifier | 代码简化和重构 |

**使用案例**:

```bash
/review-pr              # 全面审查
/review-pr tests        # 只审查测试
/review-pr errors       # 只审查错误处理
/review-pr comments     # 只审查注释
/review-pr types        # 只审查类型设计
/review-pr simplify     # 简化代码
```

**最佳实践**:
- 提交前：运行 code-reviewer 和 silent-failure-hunter
- 创建 PR 前：运行 pr-test-analyzer、comment-analyzer、type-design-analyzer
- 审查通过后：运行 code-simplifier

---

### code-simplifier - 代码简化优化

**功能**: 简化和优化代码，保持功能不变

**安装**:
```bash
/plugin install code-simplifier@claude-plugins-official
```

**Agent 定义**:
```yaml
name: code-simplifier
model: opus
```

**使用场景**:
- 代码完成后的自动优化
- 提高代码可读性
- 代码重构和简化

---

### 📝 其他代码审查插件

| 插件 | 功能 |
|------|------|
| `coderabbit` | AI 代码审查伙伴，使用 40+ 静态分析器 |
| `optibot` | 捕获生产破坏性 bug 和安全漏洞 |
| `autofix-bot` | 检测安全漏洞和代码质量问题 |

---

## 💾 数据库与存储插件

### mongodb - MongoDB 官方插件

**功能**: MongoDB 官方 Claude 插件（MCP 服务器 + 技能）

**安装**:
```bash
/plugin install mongodb@claude-plugins-official
```

**功能特性**:
- 连接数据库、探索数据
- 管理集合、优化查询
- 生成可靠代码
- 实现最佳实践
- 开发高级功能

**多平台支持**:
| 平台 | 安装命令 |
|------|----------|
| Claude Code | `/plugin install mongodb` |
| Cursor | `/add-plugin mongodb` |
| Gemini CLI | `gemini extensions install https://github.com/mongodb/agent-skills` |
| Copilot CLI | `/plugin install https://github.com/mongodb/agent-skills.git` |

---

### supabase - Supabase 后端集成

**功能**: Supabase MCP 集成，用于数据库操作、认证、存储

**安装**:
```bash
/plugin install supabase@claude-plugins-official
```

**核心组件**:
- MCP 服务器 - 远程连接 Supabase 项目
- 技能集 - Auth、Storage、Edge Functions、Realtime 指导
- Postgres 最佳实践 - 性能优化与 Schema 设计

---

### pinecone - Pinecone 向量数据库

**功能**: Pinecone 向量数据库集成

**安装**:
```bash
/plugin install pinecone@claude-plugins-official
```

**配置**:
```bash
export PINECONE_API_KEY="your-api-key-here"
```

**斜杠命令**:
| 命令 | 功能 |
|------|------|
| `/pinecone:help` | 所有可用技能概述 |
| `/pinecone:quickstart` | 交互式快速入门 |
| `/pinecone:query` | 自然语言查询索引 |
| `/pinecone:assistant` | Pinecone 助手全功能 |
| `/pinecone:mcp` | MCP 服务器工具参考 |

**MCP 工具**:
- `list-indexes` - 列出所有索引
- `search-records` - 搜索记录
- `create-index-for-model` - 创建带嵌入的索引
- `upsert-records` - 插入或更新记录

**使用案例**:
```
"Create a Pinecone assistant from my docs"
"Upload files from ./docs to my-assistant"
"Ask my assistant about authentication"
```

---

### firebase - Firebase 集成

**功能**: Google Firebase MCP 集成

**安装**:
```bash
/plugin install firebase@claude-plugins-official
```

**功能**:
- 管理 Firestore 数据库
- 认证管理
- 云函数
- 托管和存储

---

### azure-cosmos-db-assistant - Azure Cosmos DB 专家助手

**功能**: Azure Cosmos DB 深度专业知识，涵盖数据建模、查询优化、性能调优和最佳实践

**安装**:
```bash
/plugin install azure-cosmos-db-assistant@claude-plugins-official
/reload-plugins
```

**包含内容**:
- **技能**: 73 条跨 10 个类别的最佳实践规则
- **Agent**: 专业 Cosmos DB 专家代理
- **Commands**: 代码审查和技能重新生成命令

**技能类别**:
| 类别 | 规则数 | 内容 |
|------|--------|------|
| 数据建模 | 11 条 | 嵌入vs引用、反规范化策略 |
| 分区键设计 | 7 条 | 分区策略、热分区避免 |
| 查询优化 | 6 条 | RU 成本优化、查询性能 |
| SDK 最佳实践 | 19 条 | 连接管理、重试策略 |
| 索引策略 | 5 条 | 索引优化、复合索引 |
| 吞吐量与扩展 | 5 条 | RU/s 配置、自动扩展 |
| 全球分发 | 6 条 | 多区域部署、一致性级别 |
| 监控与诊断 | 5 条 | 指标监控、故障排除 |
| 设计模式 | 3 条 | 常见架构模式 |
| 向量搜索 | 6 条 | RAG、向量索引 |

**命令列表**:
| 命令 | 功能 |
|------|------|
| `/azure-cosmos-db-assistant:cosmos-review` | 审查代码是否符合最佳实践 |
| `/azure-cosmos-db-assistant:generate-skills` | 从上游 agent-kit 重新生成技能 |
| `/azure-cosmos-db-assistant:cosmos-setup` | 配置可选的 MCP Toolkit 连接 |

**使用场景**:
- 数据建模决策（嵌入 vs 引用）
- 分区键设计优化
- 查询性能调优和 RU 成本降低
- 多租户 SaaS 应用架构
- 向量搜索和 RAG 实现
- SDK 代码审查

**使用案例**:
```bash
# 案例1: 审查数据模型
"审查此应用程序的 Cosmos DB 数据模型"

# 案例2: 分区键建议
"多租户 SaaS 应用应使用什么分区键？"

# 案例3: 查询优化
"优化此 Cosmos DB 查询以降低 RU 成本"

# 案例4: 代码审查
/azure-cosmos-db-assistant:cosmos-review

# 案例5: 向量搜索
"如何在 Cosmos DB 中设置 RAG 向量搜索？"
```

**可选配置**: MCP Toolkit 集成（用于连接实时 Azure Cosmos DB 账户），详见 [SETUP.md](https://github.com/AzureCosmosDB/cosmosdb-claude-code-plugin/blob/main/SETUP.md)

---

### cockroachdb - CockroachDB 分布式数据库

**功能**: 直接访问 CockroachDB 数据库，探索模式、编写优化 SQL、调试查询、管理分布式集群

**安装**:
```bash
/install-plugin cockroachdb@claude-plugins-official
```

**前置要求**:
```bash
# 安装 MCP Toolbox for Databases (v0.27.0+)
brew install mcp-toolbox
```

**环境变量配置**:
```bash
export COCKROACHDB_HOST="your-cluster-host"
export COCKROACHDB_PORT="26257"
export COCKROACHDB_USER="your-user"
export COCKROACHDB_PASSWORD="your-password"
export COCKROACHDB_DATABASE="your-database"
export COCKROACHDB_SSLMODE="verify-full"
```

**MCP 工具**:
| 工具名称 | 功能描述 |
|---------|---------|
| cockroachdb-execute-sql | 执行 SQL 语句（SELECT、DDL、DML）|
| cockroachdb-list-schemas | 列出数据库中的所有模式 |
| cockroachdb-list-tables | 列出表及其列、类型和约束 |

**CockroachDB Cloud MCP 工具**:
| 工具名称 | 功能描述 |
|---------|---------|
| list_clusters | 列出所有可访问的集群 |
| get_cluster | 获取详细的集群信息 |
| list_databases | 列出集群中的数据库 |
| list_tables | 列出数据库中的表 |
| get_table_schema | 获取表的详细模式 |
| select_query | 执行 SELECT 语句 |
| explain_query | 执行 EXPLAIN 语句 |
| show_running_queries | 列出当前执行的查询 |
| create_database | 创建新数据库（需写入权限）|
| create_table | 创建新表（需写入权限）|
| insert_rows | 向表中插入行（需写入权限）|

**专业代理**:
| 代理名称 | 功能描述 |
|---------|---------|
| cockroachdb-dba | DBA 专家 — 性能调优、模式审查、集群诊断 |
| cockroachdb-developer | 应用开发专家 — ORM 配置、重试逻辑、事务模式 |
| cockroachdb-operator | 运维/SRE 专家 — 集群运维、监控、备份、扩展、故障处理 |

**安全钩子**:
| 钩子名称 | 触发条件 | 功能描述 |
|---------|---------|---------|
| validate-sql | SQL 执行前 | 阻止 DROP DATABASE、TRUNCATE；对 SERIAL、多 DDL 事务发出警告 |
| check-sql-files | 文件写入/编辑后 | 扫描 SQL/代码文件中的反模式 |

**使用场景**:
- 分布式 SQL 数据库开发
- 查询性能优化和调试
- 集群运维和监控
- 模式设计和迁移
- 多区域部署管理

**使用案例**:
```bash
# 案例1: 创建 Serverless 集群
ccloud cluster create serverless my-cluster us-east-1 --cloud AWS -o json

# 案例2: 连接数据库
ccloud cluster connection-string my-cluster --database myapp --sql-user maxroach -o json

# 案例3: 查询运行状态
ccloud cluster info my-cluster -o json

# 案例4: 配置备份
ccloud cluster backup config update my-cluster --frequency 60 --retention 60

# 案例5: 查看监控
ccloud audit list --limit 10 -o json
```

---

### dataverse - Microsoft Dataverse 技能

**功能**: AI 代理通过自然语言构建和管理 Microsoft Dataverse 解决方案

**安装**:
```bash
/plugin marketplace add microsoft/Dataverse-skills
/plugin install dataverse@dataverse-skills
```

**包含内容**:
- **6 项技能**: 连接设置、元数据创作、解决方案管理、数据写入、查询/分析、工具路由
- **MCP 服务器**: Dataverse Web API 访问
- **身份验证脚本**: 认证和 MCP 客户端启用

**技能列表**:
| 技能 | 功能 |
|------|------|
| 连接设置 | 配置 Dataverse 环境连接 |
| 元数据创作 | 创建和管理表、字段、关系 |
| 解决方案管理 | 导入/导出解决方案 |
| 数据写入 | 插入、更新、删除记录 |
| 查询/分析 | 使用 FetchXML 和 Web API 查询数据 |
| 工具路由 | 智能路由到正确的工具 |

**前置要求**:
- Microsoft Dataverse 环境（Power Apps、Dynamics 365 或 Power Platform）
- Python 3.10+
- Node.js 18+

**使用场景**:
- 通过自然语言创建 Dataverse 表
- 管理解决方案和元数据
- 执行数据写入和查询操作
- 自动化 Dataverse 环境配置
- Power Platform 开发

**使用案例**:
```bash
# 案例1: 创建表
"Create a support ticket table with customer and agent lookups"

# 案例2: 查询数据
"List all contacts created in the last 7 days"

# 案例3: 创建解决方案
"Create a new solution named 'CustomerManagement'"

# 案例4: 本地测试
claude --plugin-dir "<path/to/repo>/.github/plugins/dataverse"
```

**安全特性**:
- MCP 授权：需开发者认证、租户管理员同意
- 安全角色强制：每个 API 调用服务器端授权
- 令牌安全：凭据存储在操作系统本机凭据存储

---

### neon - Neon Serverless Postgres

**功能**: Neon Serverless Postgres 智能代理集成，管理项目和数据库

**安装**:
```bash
npx skills add neondatabase/agent-skills
# 或 Claude Code 插件方式
/plugin marketplace add neondatabase/agent-skills
/plugin install neon-postgres@neon
```

**可用技能**:
| 技能 | 功能 |
|------|------|
| Neon Postgres | Serverless Postgres 文档和最佳实践综合索引 |
| Claimable Postgres | 即时配置临时 Postgres 数据库（neon.new），无需登录或信用卡 |
| Neon Postgres Egress Optimizer | 诊断并修复过多 Postgres 出站流量，降低账单 |

**使用场景**:
- Serverless PostgreSQL 开发
- 快速创建临时数据库用于测试
- 连接方式推荐（Drizzle ORM、serverless driver）
- Neon Auth 集成
- 成本优化和出站流量分析

**使用案例**:
```bash
# 案例1: 入门
"Get started with Neon"

# 案例2: 推荐连接方式
"Recommend a connection method for this project"

# 案例3: ORM 集成
"Set up Drizzle ORM with Neon"

# 案例4: Neon Auth
"Set up Neon Auth for my Next.js app"

# 案例5: 快速临时数据库
"Give me a quick temporary Postgres database"

# 案例6: 成本分析
"Why is my Neon bill so high?"

# 案例7: API 操作
"Create a new Neon branch using the API"

# 案例8: Edge 函数
"Use the serverless driver for edge functions"
```

---

### planetscale - PlanetScale 数据库集成

**功能**: 访问 PlanetScale 组织、数据库、分支、模式和 Insights 数据

**安装**:
```bash
/plugin marketplace add planetscale/claude-plugin
/plugin install planetscale@planetscale
```

**验证安装**:
```bash
/mcp  # 查看 planetscale MCP 服务器
```

**功能特性**:
- 查询数据库数据
- 发现慢查询（Insights）
- 获取组织和账户信息
- 管理数据库分支

**使用场景**:
- MySQL 兼容的 Serverless 数据库开发
- 分支工作流（开发、测试、生产）
- 查询性能分析
- 数据库模式探索

**使用案例**:
```bash
# 案例1: 探索数据库模式
"Show me the schema for my users table"

# 案例2: 分析慢查询
"What are the slowest queries in my database?"

# 案例3: 创建分支
"Create a new branch from main for feature development"

# 案例4: 数据查询
"Query the orders table for the last 30 days"
```

---

### prisma - Prisma ORM 集成

**功能**: Prisma MCP 集成，用于 Postgres 数据库管理、模式迁移、SQL 查询和连接字符串管理

**安装**:
```bash
/plugin install prisma@claude-plugins-official
```

**功能特性**:
- 管理 Prisma Postgres 数据库
- 运行数据库迁移
- 执行 SQL 查询
- 管理连接字符串
- Schema 设计和优化

**使用场景**:
- Prisma ORM 开发
- 数据库模式管理
- 迁移工作流
- 类型安全的数据库访问

**使用案例**:
```bash
# 案例1: 创建 Prisma Postgres 数据库
"Provision a new Prisma Postgres database"

# 案例2: 运行迁移
"Run the pending migrations"

# 案例3: 查询数据
"Query all users created this month"

# 案例4: Schema 设计
"Help me design a schema for an e-commerce application"
```

---

### bigdata-com - 金融研究和分析工具

**功能**: Bigdata.com 金融研究和分析工具，提供结构化和非结构化金融数据

**安装**:
```bash
/plugin install bigdata-com@claude-plugins-official
```

**功能特性**:
- MCP 工具集成：检索结构化和非结构化金融数据
- Bigdata MCP 连接器：直接连接 Bigdata.com 平台
- 金融研究分析师技能：专业金融分析能力

**数据来源**:
- 新闻和新闻稿
- 监管文件
- 盈利电话会议记录
- 替代数据

**使用场景**:
- 金融研究和投资分析
- 市场情报收集
- 监管文件分析
- AI 代理金融数据支持

**使用案例**:
```bash
# 案例1: 金融新闻研究
"Retrieve recent news about Tesla's earnings"

# 案例2: 监管文件分析
"Find SEC filings for Apple Inc."

# 案例3: 盈利电话会议
"Get the latest earnings call transcript for Microsoft"

# 案例4: 市场分析
"Analyze market sentiment for tech sector stocks"
```

**配置选项**:
- 需要有效的 Bigdata.com 账户和 API 访问权限
- 参考：https://docs.bigdata.com/mcp-reference/plugins/bigdata-com

---

### databases-on-aws - AWS 数据库专家

**功能**: AWS 数据库产品组合专家指导，设计模式、执行查询、处理迁移、选择合适的数据库

**安装**:
```bash
/plugin marketplace add awslabs/agent-plugins
/plugin install databases-on-aws@agent-plugins-for-aws
```

**支持平台**:
- Claude Code
- Codex
- Cursor

**前置要求**:
- Claude Code >= 2.1.29 或 Cursor >= 2.5
- 已配置适当凭证的 AWS CLI

**使用场景**:
- AWS 数据库架构设计
- 数据库迁移规划
- 查询优化
- 数据库选型建议
- Aurora DSQL 数据库指导

**使用案例**:
```bash
# 案例1: 数据库选型
"What AWS database should I use for a real-time gaming leaderboard?"

# 案例2: 架构设计
"Design a schema for a multi-tenant SaaS application on Aurora"

# 案例3: 迁移规划
"Plan a migration from MongoDB to DynamoDB"

# 案例4: 成本优化
"How can I reduce my RDS costs?"
```

---

### goodmem - AI 代理记忆基础设施

**功能**: GoodMem 记忆基础设施，支持 RAG 和深度研究代理

**安装**:
```bash
# 官方市场安装
/plugin install goodmem
# 或从仓库安装
/plugin marketplace add PAIR-Systems-Inc/goodmem-claude-code-plugin
/plugin install goodmem@goodmem-plugins
```

**环境变量配置**:
```bash
export GOODMEM_BASE_URL="your-server-url"
export GOODMEM_API_KEY="gm_your-api-key"  # 以 gm_ 开头
```

**包含技能**:
| 技能 | 功能 |
|------|------|
| goodmem:help | 设置指南、技能概述、示例工作流 |
| goodmem:python | Python SDK 参考 |
| goodmem:mcp | MCP 工具参考（41+ 工具）|

**MCP 工具**:
- goodmem_configure — 设置服务器凭据
- goodmem_lookup_model — 查找模型信息（79 个模型：29 个嵌入器、34 个 LLM、16 个重新排序器）
- 嵌入器/LLM/重新排序器/空间/记忆的 CRUD 操作
- OCR、用户管理、API 密钥管理

**使用场景**:
- **深度研究代理**: 创建嵌入器和空间，获取研究论文，跨知识库检索和综合信息
- **RAG 管道**: 配置嵌入器、重新排序器和 LLM，存储源材料，检索相关上下文
- **自学支持代理**: 存储历史问题和解决方案，搜索匹配的新问题

**使用案例**:
```bash
# 案例1: 配置服务器
"Configure GoodMem with server url https://api.goodmem.io and api key gm_xxx"

# 案例2: 创建嵌入器
"Create an embedder using the text-embedding-3-small model"

# 案例3: 创建空间
"Create a space for my research papers"

# 案例4: 存储记忆
"Store this document as a memory in my research space"

# 案例5: 检索信息
"Search my memories for information about machine learning"
```

**核心特性**:
- **自动推断**: 创建嵌入器、LLM 或重新排序器时，自动填充提供商、端点、维度等字段
- **凭据验证**: SaaS 提供商需要 API 凭据，缺失时会抛出明确错误

---

## ☁️ 云服务与部署插件

### vercel - Vercel 部署平台

**功能**: Vercel 生态系统知识图谱和技能库

**安装**:
```bash
npx plugins add vercel/vercel-plugin
```

**命令列表**:
| 命令 | 用途 |
|------|------|
| `/vercel-plugin:bootstrap` | 引导项目 |
| `/vercel-plugin:deploy` | 部署到 Vercel |
| `/vercel-plugin:env` | 管理环境变量 |
| `/vercel-plugin:status` | 项目状态概览 |
| `/vercel-plugin:marketplace` | 发现市场集成 |

**技能库 (25个)**:
| 技能 | 覆盖范围 |
|------|----------|
| `ai-gateway` | 统一模型 API、供应商路由 |
| `ai-sdk` | AI SDK v6，流式传输、工具调用 |
| `deployments-cicd` | 部署和 CI/CD |
| `nextjs` | App Router、Server Components |
| `vercel-functions` | Serverless、Edge、Cron Jobs |
| `vercel-storage` | Blob、Edge Config、Redis |

**专家代理 (3个)**:
| 代理 | 专业领域 |
|------|----------|
| `deployment-expert` | CI/CD 管道、部署策略 |
| `performance-optimizer` | Core Web Vitals、缓存 |
| `ai-architect` | AI 应用设计、模型选择 |

**使用案例**:
```
/vercel-plugin:deploy prod
/vercel-plugin:ai-sdk
```

---

### railway - Railway 部署

**功能**: Railway 平台应用部署和管理

**安装**:
```bash
/plugin install railway@claude-plugins-official
```

**使用场景**:
- 应用快速部署
- 数据库配置
- 环境变量管理
- 日志和监控

**使用案例**:
```bash
# 案例1: 部署应用
"将 Node.js 应用部署到 Railway"

# 案例2: 数据库配置
"创建 PostgreSQL 数据库并获取连接字符串"

# 案例3: 环境配置
"设置应用环境变量和密钥"

# 案例4: 自定义域名
"配置自定义域名和 SSL"

# 案例5: 监控排查
"查看应用日志排查部署问题"
```

---

### cloudflare - Cloudflare 开发者平台

**功能**: Cloudflare Workers、Durable Objects、R2、D1 等边缘计算服务开发

**安装**:
```bash
/plugin install cloudflare@claude-plugins-official
```

**使用场景**:
- 边缘函数开发（Workers）
- 有状态边缘应用（Durable Objects）
- 对象存储（R2）
- 边缘数据库（D1）
- Pages 静态站点部署

**使用案例**:
```bash
# 案例1: 创建 Worker
"创建一个处理 API 请求的 Worker，实现缓存和转发"

# 案例2: Durable Objects
"构建一个实时协作应用，使用 Durable Objects 管理状态"

# 案例3: R2 存储
"配置 R2 存储桶，实现文件上传和 CDN 分发"

# 案例4: D1 数据库
"设计 D1 数据库表结构，实现用户数据存储"

# 案例5: Pages 部署
"部署 Next.js 应用到 Cloudflare Pages"
```

---

### 🚀 其他部署插件

| 插件 | 功能 |
|------|------|
| `deploy-on-aws` | AWS 部署 |
| `azure-skills` | Azure 云资源管理 |
| `followrabbit` | GCP 云成本优化 |

---

## 🔒 安全与测试插件

### security-guidance - 安全提醒 Hook

**功能**: 编辑文件时警告潜在安全问题

**安装**:
```bash
/plugin install security-guidance@claude-plugins-official
```

**触发方式**: 自动（PreToolUse hook，匹配 Edit|Write）

**检测内容**:
- 命令注入
- XSS 跨站脚本
- SQL 注入
- 不安全代码模式

---

### semgrep - Semgrep 安全扫描

**功能**: 实时安全漏洞检测

**安装**:
```bash
/plugin install semgrep@claude-plugins-official
```

---

### sonarqube - SonarQube 代码质量

**功能**: 自动执行 SonarQube 代码质量和安全

**安装**:
```bash
/plugin install sonarqube@claude-plugins-official
```

**功能特性**:
- 7,000+ 规则
- Secrets 扫描
- 质量门
- PostToolUse hooks 每次编辑后运行分析

---

### playwright - 浏览器自动化测试

**功能**: Microsoft 的浏览器自动化和 E2E 测试

**安装**:
```bash
/plugin install playwright@claude-plugins-official
```

**功能**:
- 与网页交互
- 截图
- 填写表单
- 点击元素
- 自动化浏览器测试工作流

---

### aikido - Aikido 安全扫描

**功能**: 集成 Aikido Security 的 SAST、密钥泄露检测和 IaC 漏洞扫描

**安装**:
```bash
/plugin install aikido@claude-plugins-official
```

**配置选项**:
- 需要配置 Aikido MCP 服务器连接
- 详细配置参考: https://help.aikido.dev/ai-and-dev-tools/aikido-mcp/anthropic-claude-code-mcp

**使用场景**:
- 实时检测代码中的安全漏洞（SAST）
- 发现暴露的密钥和机密信息
- 检测基础设施即代码配置错误
- 在代码提交前自动修复安全问题

**使用案例**:
```bash
# 案例1: 开发时实时扫描
# 编写代码时插件会自动扫描并提示安全问题

# 案例2: 请求 Claude 修复安全问题
"Scan my authentication code for security vulnerabilities"
"Check if there are any exposed secrets in this project"
"Review my Terraform files for IaC misconfigurations"
```

**官方文档**: https://help.aikido.dev/mcp/anthropic-claude-code-mcp

---

### autofix-bot - DeepSource 代码审查代理

**功能**: 结合 5,000+ 静态分析器检测安全漏洞、代码质量问题和硬编码密钥

**安装**:
```bash
/plugin install autofix-bot@claude-plugins-official
```

**使用场景**:
- 检测代码中的安全漏洞和 CVE
- 发现硬编码的密钥和凭据
- 分析代码质量问题
- 扫描依赖项中的已知漏洞
- 自动修复代码问题

**使用案例**:
```bash
# 案例1: 扫描项目安全问题
"Scan my project for security vulnerabilities"

# 案例2: 检查硬编码密钥
"Check for hardcoded secrets in my codebase"

# 案例3: 依赖漏洞扫描
"Scan my dependencies for known CVEs"

# 案例4: 代码质量检查
"Review my code for quality issues and suggest fixes"
```

**特点**:
- 5,000+ 静态分析器
- 支持 30+ 编程语言
- 自动修复建议

---

### nightvision - NightVision DAST 扫描

**功能**: 白盒辅助的 DAST 动态应用安全测试和 API 发现平台

**安装**:
```bash
# 从终端安装
claude plugin marketplace add nvsecurity/skills
claude plugin install nightvision@nvsecurity

# 或从 Claude Code 内部安装
/plugin marketplace add nvsecurity/skills
/plugin install nightvision@nvsecurity
```

**技能列表**:
| 技能 | 功能 |
|------|------|
| `scan-configuration` | 配置 DAST 扫描、认证、项目管理和范围定义 |
| `scan-triage` | 解读扫描结果、漏洞优先级排序、修复建议 |
| `api-discovery` | 从源代码提取 OpenAPI 规范 |
| `ci-cd-integration` | GitHub Actions、GitLab CI、Jenkins 等集成 |

**使用场景**:
- 动态安全扫描（DAST）
- API 接口发现和 OpenAPI 规范提取
- 漏洞代码回溯定位
- CI/CD 安全测试集成

**使用案例**:
```bash
# 案例1: 配置并运行扫描
"Set up a NightVision scan for my API running on localhost:8080"

# 案例2: 解读扫描结果
"Triage the results from my last scan and suggest fixes"

# 案例3: CI/CD 集成
"Add NightVision to my GitHub Actions workflow"

# 案例4: API 规范提取
"Extract an OpenAPI spec from this Django project"

# 案例5: 使用斜杠命令
/scan-configuration
/scan-triage
/api-discovery
/ci-cd-integration
```

**配置选项**:
- 支持多种认证方式：Playwright、headers、cookies
- 支持私有网络扫描配置
- 扫描范围排除设置

---

### sonatype-guide - 软件供应链安全

**功能**: Sonatype 软件供应链情报和依赖安全分析，检查依赖漏洞并推荐安全版本

**安装**:
```bash
/plugin install sonatype-guide@claude-plugins-official
```

**配置选项**:
```bash
# 方式一: 设置环境变量 (推荐)
export SONATYPE_GUIDE_TOKEN="your-token-here"

# 方式二: 在 .claude/settings.json 中配置
{
  "env": {
    "SONATYPE_GUIDE_TOKEN": "your-token-here"
  }
}
```

**获取 Token**: 访问 https://guide.sonatype.com/settings/tokens 生成

**使用场景**:
- 安装或升级包前主动评估依赖安全性
- 分析依赖漏洞（CVE 和严重性分数）
- 获取安全版本推荐和升级路径
- 扫描依赖清单的安全、许可证和合规问题
- 比较不同库的安全性

**使用案例**:
```bash
# 案例1: 扫描依赖漏洞
"Scan my package.json for vulnerable dependencies"

# 案例2: 获取安全版本推荐
"What's the most secure version of spring-core I should use?"

# 案例3: 比较库的安全性
"Should I use axios or got for HTTP requests?"

# 案例4: 审计项目依赖
"Audit my pom.xml for security issues"

# 案例5: 许可证合规检查
"Check my dependencies for license compliance issues"
```

**特点**:
- 开发者信任评分
- 破坏性变更分析
- 直接风险与传递依赖风险区分

---

### ai-plugins - Endor Labs 供应链安全

**功能**: Endor Labs 软件供应链风险管理，扫描、优先级排序和修复安全风险

**安装**:
```bash
# 方式一: 推荐
npm install -g skills
npx skills add endorlabs/ai-plugins

# 方式二: Claude Code 市场安装
/plugin marketplace add endorlabs/ai-plugins
/plugin install ai-plugins@endorlabs
```

**配置选项**:
- 认证方式: 浏览器/Google OAuth (推荐) 或 API 密钥
- 需要指定 Endor Labs 命名空间

**使用场景**:
- 自动化 endorctl 工具安装和配置
- 依赖项生命周期管理
- 开源软件安全扫描
- 软件供应链风险评估

**使用案例**:
```bash
# 案例1: 初始设置
"set up endorctl"

# 案例2: 安装并认证
"install endorctl and authenticate with Endor Labs"

# 案例3: 切换命名空间
"switch to namespace my-company.my-project"

# 案例4: 重新认证
"re-authenticate endorctl with a different account"

# 案例5: 扫描项目风险
"Scan my project for supply chain security risks"
```

**支持平台**:
- macOS (Intel 和 ARM)
- Linux
- Windows

---

### stagehand - 浏览器自动化

**功能**: 使用 Stagehand 进行浏览器自动化，通过自然语言控制网页交互和数据提取

**安装**:
```bash
# 添加 marketplace
/plugin marketplace add browserbase/skills

# 安装插件
/plugin install browse@browserbase
```

**技能列表**:
| 技能 | 功能 |
|------|------|
| `browser` | 浏览器自动化交互，支持反检测和 CAPTCHA 解决 |
| `browserbase-cli` | 使用 bb CLI 进行 Functions 和平台 API 操作 |
| `functions` | 部署无服务器浏览器自动化到云端 |
| `site-debugger` | 诊断和修复失败的浏览器自动化 |
| `bb-usage` | 显示使用统计和成本预测 |
| `cookie-sync` | 同步本地 Chrome Cookie 到 Browserbase |
| `fetch` | 获取静态页面 HTML/JSON |
| `search` | 搜索网页返回结构化结果 |
| `ui-test` | AI 对抗性 UI 测试 |

**使用场景**:
- 网页内容提取和爬取
- Web 应用自动化测试
- 表单自动填写和提交
- 截图和数据采集
- 本地应用 QA 测试

**使用案例**:
```bash
# 案例1: 提取网页内容
"Go to Hacker News, get the top post comments, and summarize them"

# 案例2: 本地应用测试
"QA test http://localhost:3000 and fix any bugs you encounter"

# 案例3: 自动化任务
"Order me a pizza, you're already signed in on Doordash"

# 案例4: 使用 CLI 命令
"Use bb to list my Browserbase projects and show the output as JSON"

# 案例5: 初始化云函数
"Initialize a new Browserbase Function with bb functions init"

# 案例6: 浏览器环境配置
browse env local              # 启动干净隔离浏览器
browse env local --auto-connect  # 重用现有 Chrome 会话
```

**配置选项**:
- `browse env local`: 启动干净隔离浏览器
- `browse env local --auto-connect`: 重用现有本地 Chrome 会话
- Cookie 同步刷新: `rm -rf .chrome-profile`

**故障排除**:
- Chrome 未找到: 从 Google Chrome 官网下载安装
- Linux: `sudo apt install google-chrome-stable`

---

### 🛡️ 其他安全插件

| 插件 | 功能 |
|------|------|
| `coderabbit` | AI 代码审查伙伴，使用 40+ 静态分析器 |
| `optibot` | 捕获生产破坏性 bug 和安全漏洞 |

---

## 📈 监控与分析插件

### sentry - Sentry 错误监控

**功能**: Sentry 错误监控和性能追踪

**安装**:
```bash
/install-plugin sentry
```

**斜杠命令**: `/seer <query>`

**功能特性**:
- 全栈式错误监控集成
- 生产环境问题定位与修复
- 代码审查上下文集成
- 监控告警体系配置

**支持平台**:
- Next.js, React Native, iOS, Python, Go, Ruby 等

**使用案例**:
```bash
# SDK 安装
"Add Sentry to my Next.js app"

# 问题查询
/seer What are the top errors in the last 24 hours?
/seer Which issues are affecting the most users?

# 代码审查
"Review PR #118 and fix the Sentry comments"

# 监控配置
"Create a Slack alert for new high-priority issues"
"Monitor my OpenAI calls with Sentry"
```

---

### amplitude - Amplitude 分析平台

**功能**: 将 AI 编码助手转变为产品经理和数据分析利器

**安装**:
```bash
/plugin marketplace add amplitude/mcp-marketplace
/plugin install amplitude@amplitude
```

**核心分析技能**:
| 技能 | 功能 |
|------|------|
| create-chart | 根据自然语言创建图表 |
| create-dashboard | 构建仪表板 |
| analyze-chart | 深入分析图表趋势 |
| analyze-dashboard | 审查仪表板 |

**产品洞察技能**:
| 技能 | 功能 |
|------|------|
| analyze-experiment | A/B 测试设计和分析 |
| analyze-feedback | 将反馈综合为主题 |
| discover-opportunities | 发现产品机会 |

**简报技能**:
| 技能 | 功能 |
|------|------|
| daily-brief | 早晨简报 |
| weekly-brief | 周度趋势摘要 |

---

### posthog - PostHog 分析

**功能**: 访问 PostHog 分析、功能标志、实验

**安装**:
```bash
/plugin install posthog@claude-plugins-official
```

---

### pagerduty - PagerDuty 风险评分

**功能**: 根据历史事件数据对预提交差异进行评分

**安装**:
```bash
/plugin install pagerduty@claude-plugins-official
```

---

## 📋 项目管理与协作插件

### atlassian - Jira/Confluence 集成

**功能**: 连接 Jira 和 Confluence

**服务端点**: `https://mcp.atlassian.com/v1/mcp`

**安装**:
```bash
/plugin install atlassian@claude-plugins-official
```

**功能**:
- 搜索和摘要 Jira、Confluence 内容
- 创建或更新问题、页面
- 自动生成工单

**使用案例**:
```
# Jira
"查找 Project Alpha 中所有未关闭的缺陷"
"创建一个名为 'Redesign onboarding' 的史诗"

# Confluence
"总结 Q2 规划页面"
"创建名为 'Team Goals Q3' 的页面"

# Compass
"基于当前代码库创建服务组件"
"什么依赖 api-gateway 服务？"
```

---

### linear - Linear Issue 追踪

**功能**: Linear issue 追踪集成

**安装**:
```bash
/plugin install linear@claude-plugins-official
```

**功能**:
- 创建 issue
- 管理项目
- 更新状态
- 跨工作区搜索

---

### asana - Asana 项目管理

**功能**: Asana 项目管理集成

**安装**:
```bash
/plugin install asana@claude-plugins-official
```

**功能**:
- 创建和管理任务
- 搜索项目
- 更新分配
- 跟踪进度

---

### notion - Notion 工作区集成

**功能**: Notion 工作区集成

**安装**:
```bash
/plugin install notion@claude-plugins-official
```

**功能**:
- 搜索页面
- 创建和更新文档
- 管理数据库
- 访问团队知识库

---

### github - GitHub 仓库管理

**功能**: 官方 GitHub MCP 服务器

**安装**:
```bash
/plugin install github@claude-plugins-official
```

**功能**:
- 创建 issue
- 管理 PR
- 审查代码
- 搜索仓库
- 与 GitHub API 交互

---

### gitlab - GitLab DevOps 集成

**功能**: GitLab DevOps 平台集成

**安装**:
```bash
/plugin install gitlab@claude-plugins-official
```

**功能**:
- 管理仓库、MR
- CI/CD 管道
- Issue 和 Wiki

---

### box - Box 内容管理集成

**功能**: 直接在 Claude Code 中操作 Box 内容，搜索文件、整理文件夹、团队协作，使用 Box AI 回答问题、总结文档、提取数据

**安装**:
```bash
/plugin install box@claude-plugins-official
```

**前置条件**:
- Box CLI（可选）：从 developer.box.com/guides/cli 安装
- BOX_ACCESS_TOKEN（可选）：Box CLI 不可用时的直接 REST 验证

**功能特性**:
- 搜索文件和文件夹
- 整理文件夹结构
- 团队协作共享
- Box AI 文档问答、摘要、数据提取
- Webhook 配置和事件处理

**使用场景**:
- 实现 Box 内容工作流
- 构建文档驱动流程
- 排查 Box 集成问题

**使用案例**:
```bash
# 文件操作
"Add Box file upload to my app"
"Create a shared link for this folder"
"Set up Box webhooks for new file events"

# 文档处理
"Search my Box account for invoices"
"Use Box AI to classify documents"
"Wire webhooks to process new uploads"

# 故障排查
"Debug 401 errors with my Box JWT auth"
"Fix webhook signature verification"
```

**配置选项**:
- BOX_ACCESS_TOKEN: 直接 REST 认证令牌

**工具优先级**: MCP > Box CLI > 直接 REST

---

### circleback - 会议与对话上下文集成

**功能**: 搜索和访问会议记录、电子邮件、日历事件，获取完整对话上下文

**安装**:
```bash
/plugin install circleback@claude-plugins-official
```

**功能特性**:
- 搜索会议记录
- 访问电子邮件内容
- 查看日历事件
- 获取对话上下文

**使用场景**:
- 回顾会议内容和决策
- 查找邮件中的关键信息
- 了解日程安排和事件背景
- 整合多渠道沟通记录

**使用案例**:
```bash
# 会议查询
"What was discussed in yesterday's team meeting?"
"Find all meetings about the product launch"

# 邮件搜索
"Search my emails for the Q4 budget discussion"
"What did John say about the deadline?"

# 日历事件
"What's on my calendar next week?"
"Find events related to the client presentation"
```

**官方文档**: https://circleback.ai/docs/mcp

---

### coderabbit - AI 代码审查伙伴

**功能**: 使用 40+ 静态分析器进行外部代码验证，通过 AST 解析和代码图关系进行上下文感知分析

**安装**:
```bash
# 前置条件：安装并认证 CodeRabbit CLI
curl -fsSL https://cli.coderabbit.ai/install.sh | sh
coderabbit auth login

# 安装插件
/plugin install coderabbit@claude-plugins-official
```

**功能特性**:
- 40+ 集成静态分析器
- AST 解析和代码图关系分析
- 自动整合 CLAUDE.md 和项目编码指南
- 返回具体发现和建议修复
- 免费使用

**使用场景**:
- 编写或修改代码后验证
- 提交前代码检查
- 实现复杂或安全敏感逻辑
- 需要第二意见时

**命令列表**:
| 命令 | 功能 |
|------|------|
| `/coderabbit:review` | 审查所有变更 |
| `/coderabbit:review committed` | 仅审查已提交变更 |
| `/coderabbit:review uncommitted` | 仅审查未提交变更 |
| `/coderabbit:review --base main` | 与 main 分支对比 |

**使用案例**:
```bash
# 命令方式
/coderabbit:review
/coderabbit:review --base main

# 自然语言方式
"Review my code"
"Check for security issues"
"What's wrong with my changes?"
```

**配置选项**:
- 需要先完成 CodeRabbit CLI 认证

---

### intercom - 客户支持集成

**功能**: 连接 Intercom 工作区，搜索对话、分析客户支持模式、查找联系人和公司信息

**安装**:
```bash
/plugin install intercom@claude-plugins-official
```

**前置条件**:
- 拥有 Intercom 工作区
- 工作区必须托管在美国（欧盟和澳大利亚支持即将推出）

**功能特性**:
- 搜索对话内容
- 分析客户支持模式
- 查找联系人和公司信息
- 安装 Intercom Messenger
- 安全只读访问

**命令列表**:
| 命令 | 功能 |
|------|------|
| `/intercom:install-messenger [framework]` | 安装 Messenger（支持 React、Next.js、Vue.js、原生 JS） |
| `/intercom:customer-360 [email or company]` | 构建综合客户档案 |

**使用场景**:
- 分析最近支持趋势
- 调查客户问题
- 构建客户 360 视图
- 安装和配置 Messenger

**使用案例**:
```bash
# 分析支持趋势
"Show me the most common topics in open conversations this week"

# 调查客户问题
"Look up all conversations from jane@example.com and summarize her issues"

# 客户档案
/intercom:customer-360 jane@example.com

# 安装 Messenger
/intercom:install-messenger react

# 获取对话详情
"Pull up conversation #12345 and show me the full thread"
```

**访问限制**:
- 只读访问，无法创建、更新或删除数据
- 仅支持美国区域工作区
- 受 Intercom API 速率限制

---

### legalzoom - 法律指导与合同审查

**功能**: AI 驱动的合同审查，识别关键风险和重要条款，连接 LegalZoom 律师网络

**安装**:
```bash
# 方式1：通过 CLI
/plugin marketplace add legalzoom/claude-plugins
/plugin install legalzoom@legalzoom-marketplace

# 方式2：手动安装
# 下载 ZIP 后通过 Plugins 菜单上传
```

**功能特性**:
- AI 驱动的合同审查
- 识别关键风险和重要条款
- 风险评分分析
- 建议何时需要聘请律师
- 连接 LegalZoom 律师网络

**命令列表**:
| 命令 | 功能 |
|------|------|
| `/review-contract` | 深度合同分析，提供风险评分 |
| `/attorney-assist` | 连接 LegalZoom 律师，获取完整对话上下文 |

**使用场景**:
- 合同风险审查
- 法律条款分析
- 律师咨询决策
- 商业和个人法律需求

**使用案例**:
```bash
# 合同审查
/review-contract
# 分析合同中的风险条款并提供评分

# 律师协助
/attorney-assist
# 连接专业律师获取法律建议
```

---

### optibot - 生产环境代码审查

**功能**: AI 代码审查，捕获生产环境破坏性 bug、业务逻辑问题和安全漏洞

**安装**:
```bash
# 方式1：通过 CLI
/plugin marketplace add Optimal-AI/optibot-skill
/plugin install optibot@optimal-ai

# 方式2：通过 Claude Code 对话
/plugin > Marketplace > Add: Optimal-AI/optibot-skill
/plugin > Discover > optibot
/reload-plugins
```

**前置条件**:
- Optibot 账户（免费注册：https://agents.getoptimal.ai/signup）

**认证方式**:
```bash
# 交互式认证（90 天令牌）
optibot login

# CI/CD 环境
export OPTIBOT_API_KEY=optk_...
```

**功能特性**:
- 代码变更审查
- 分支差异比较
- 补丁文件审查
- API 密钥管理
- CI/CD 集成

**使用场景**:
- 本地变更审查
- 分支合并前检查
- 安全漏洞检测
- CI/CD 自动审查

**使用案例**:
```bash
# 自然语言指令
"review my changes"           # 审查未提交的本地变更
"review my branch"            # 将当前分支与 main 比较
"review this diff"            # 审查任意补丁文件
"set up optibot"              # 引导完成认证设置
"create an API key for CI"    # 创建并显示新的 API 密钥
```

**CI/CD 集成 (GitHub Actions)**:
```yaml
- name: Optibot Review
  env:
    OPTIBOT_API_KEY: ${{ secrets.OPTIBOT_API_KEY }}
  run: npx optibot review -b main
```

**配置选项**:
- OPTIBOT_API_KEY: CI/CD 环境变量认证

---

## 💬 消息通讯插件

### slack - Slack 工作区集成

**功能**: Slack 工作区集成

**安装**:
```bash
/plugin install slack@claude-plugins-official
```

**功能**:
- 搜索消息、文件、用户、频道
- 发送消息、获取历史记录
- 创建和分享画布文档

**使用案例**:
```
"搜索过去一周关于产品发布的消息"
"向 #general 频道发送部署已完成的消息"
"查找邮箱为 john@example.com 的用户"
"创建一个包含会议笔记的画布文档"
```

---

### discord - Discord 消息桥接

**功能**: Discord 机器人连接

**安装**:
```bash
/plugin install discord@claude-plugins-official
```

**配置命令**: `/discord:configure <令牌>`

**工具函数**:
| 工具 | 用途 |
|------|------|
| `reply` | 发送消息 |
| `react` | 添加 emoji 反应 |
| `edit_message` | 编辑消息 |
| `fetch_messages` | 获取历史 |
| `download_attachment` | 下载附件 |

**设置流程**:
1. 创建 Discord 应用和机器人
2. 启用 "Message Content Intent"
3. 邀请机器人到服务器
4. 配置令牌
5. 配对并锁定访问

---

### telegram - Telegram 消息桥接

**功能**: Telegram 机器人连接

**安装**:
```bash
/plugin install telegram@claude-plugins-official
```

**配置命令**: `/telegram:configure <令牌>`

**工具函数**:
| 工具 | 用途 |
|------|------|
| `reply` | 发送消息 |
| `react` | 添加表情反应 |
| `edit_message` | 编辑消息 |

**设置流程**:
1. 通过 @BotFather 创建机器人
2. 获取令牌
3. 配置并配对

---

### imessage - iMessage 消息桥接

**功能**: iMessage 消息桥接

**安装**:
```bash
/plugin install imessage@claude-plugins-official
```

**特点**:
- 直接读取 chat.db
- 通过 AppleScript 发送
- 内置访问控制

---

## 🎨 设计与前端插件

### figma - Figma 设计平台集成

**功能**: 将 Figma 设计直接集成到工作流

**安装**:
```bash
claude plugin install figma@claude-plugins-official
```

**核心功能**:
- 从选定帧生成代码
- 提取设计上下文（变量、组件、布局）
- 通过 Code Connect 重用组件
- 写入 Figma 画布

**工具列表**:
| 工具 | 功能 |
|------|------|
| `get_design_context` | 获取设计上下文 |
| `get_variable_defs` | 返回变量和样式 |
| `search_design_system` | 搜索组件、变量、样式 |
| `use_figma` | 写入 Figma |
| `generate_diagram` | 从 Mermaid 生成图表 |

**使用案例**:
```
"Generate my Figma selection in Vue"
"search for a button component"
"add a new frame to my Figma file"
"Create a flowchart for..."
```

**最佳实践**:
- 指定框架（如 "Generate iOS SwiftUI code"）
- 指定组件路径
- 分解大型选择以获得更快结果

---

### frontend-design - 前端 UI/UX 设计

**功能**: 创建独特的、生产级前端界面

**安装**:
```bash
/plugin install frontend-design@claude-plugins-official
```

**特点**:
- 高设计质量
- 避免通用 AI 美学
- 创意、精致的代码

---

### firecrawl - 网页抓取和爬虫

**功能**: 网页抓取和爬虫 CLI 集成

**安装**:
```bash
/plugin install firecrawl@claude-plugins-official
# 全局安装 CLI
npm install -g firecrawl-cli
# 认证
firecrawl login --browser
```

**核心功能**:
| 功能 | 说明 |
|------|------|
| Search | 搜索网页、新闻、图片来源 |
| Scrape | 提取干净 Markdown |
| Map | 发现网站所有 URL |
| Crawl | 从整个网站提取内容 |
| Browser | 启动云浏览器会话 |

**使用案例**:
```
"Search for 'best practices for React testing' and compile the key recommendations"
"Scrape https://docs.firecrawl.dev/introduction and summarize"
"Map all URLs on https://firecrawl.dev"
```

---

## 🖥️ LSP语言服务插件

这些插件为特定编程语言提供智能代码补全、类型检查和代码导航。

| 插件 | 语言 | 服务器 | 支持扩展名 |
|------|------|--------|------------|
| `clangd-lsp` | C/C++ | clangd | .c, .h, .cpp, .hpp |
| `csharp-lsp` | C# | csharp-ls | .cs |
| `elixir-ls-lsp` | Elixir | ElixirLS | .ex, .exs, .heex |
| `gopls-lsp` | Go | gopls | .go |
| `jdtls-lsp` | Java | Eclipse JDT.LS | .java |
| `kotlin-lsp` | Kotlin | kotlin-lsp | .kt, .kts |
| `lua-lsp` | Lua | lua-language-server | .lua |
| `php-lsp` | PHP | intelephense | .php |
| `pyright-lsp` | Python | pyright | .py, .pyi |
| `ruby-lsp` | Ruby | ruby-lsp | .rb, .rake, .erb |
| `rust-analyzer-lsp` | Rust | rust-analyzer | .rs |
| `swift-lsp` | Swift | sourcekit-lsp | .swift |
| `typescript-lsp` | TypeScript/JS | typescript-language-server | .ts, .tsx, .js, .jsx |

**安装**:
```bash
/plugin install typescript-lsp@claude-plugins-official
/plugin install pyright-lsp@claude-plugins-official
/plugin install rust-analyzer-lsp@claude-plugins-official
```

---

## 📦 其他插件

### 📚 学习类

#### explanatory-output-style

**功能**: 添加教育性见解，解释实现选择

**触发**: 自动（SessionStart hook）

---

#### learning-output-style

**功能**: 交互式学习模式，在决策点请求代码贡献

**触发**: 自动（SessionStart hook）

---

#### math-olympiad

**功能**: 数学竞赛题解答（IMO、Putnam、USAMO）

**特点**:
- 对抗性验证
- 校准弃权而非虚张声势
- 特定失败模式检测

---

### ⚙️ 自动化类

#### ralph-loop - 自引用 AI 循环

**功能**: 迭代开发的交互式自引用 AI 循环

**安装**:
```bash
/plugin install ralph-loop@claude-plugins-official
```

**命令**:
| 命令 | 功能 |
|------|------|
| `/ralph-loop "任务" --completion-promise "DONE"` | 启动循环 |
| `/cancel-ralph` | 取消循环 |

**选项**:
| 选项 | 说明 |
|------|------|
| `--max-iterations <n>` | 最大迭代次数 |
| `--completion-promise <text>` | 完成触发短语 |

**使用案例**:
```bash
/ralph-loop "Build a REST API for todos. Requirements: CRUD operations, input validation, tests. Output <promise>COMPLETE</promise> when done." --completion-promise "COMPLETE" --max-iterations 50
```

**最佳场景**:
- ✅ 明确完成标准的任务
- ✅ 需要迭代和优化的任务
- ✅ 有自动验证的任务
- ❌ 需要人工判断的任务
- ❌ 成功标准不明确的任务

---

#### zapier - 应用集成自动化

**功能**: 连接 9,000+ 应用，通过自然语言执行 40,000+ 操作

**安装**:
```bash
/plugin install zapier@claude-plugins-official
```

**配置**:
1. 访问 mcp.zapier.com 生成凭据
2. 选择认证方式（API Key 或 OAuth）
3. 在 mcp.zapier.com 启用所需操作

**工具列表 (Agentic 模式)**:
| 工具 | 功能 |
|------|------|
| `list_enabled_zapier_actions` | 查看已启用的操作 |
| `discover_zapier_actions` | 搜索可用的应用和操作 |
| `enable_zapier_action` | 启用特定操作 |
| `disable_zapier_action` | 禁用操作 |
| `execute_zapier_read_action` | 执行读取操作（查找邮件、联系人等） |
| `execute_zapier_write_action` | 执行写入操作（发送消息、创建任务等） |

**使用场景**:
- 发送 Slack 消息和创建频道
- 添加 Google Sheets 行和创建表格
- 发送 Gmail 邮件和管理标签
- 创建 Asana 任务和更新项目
- 创建 GitHub issues 和管理 PRs
- 更新 HubSpot 交易和管理联系人

**使用案例**:
```bash
# 发现和启用操作
"Discover actions for Slack"
"Enable the Gmail send email action"
"Find all available actions for Notion"

# 消息通知
"Send a Slack message to #general about the deployment"
"Post a message to the engineering channel about the release"
"Send a Discord notification to the team"

# 邮件管理
"Send an email to john@example.com about the meeting"
"Create a draft email with the project summary"
"Add a label to this email thread"

# 数据录入
"Create a new row in my Google Sheet with today's metrics"
"Add a new contact to my CRM"
"Log this support ticket in Airtable"

# 任务管理
"Create an Asana task for the new feature request"
"Add a Trello card to the 'To Do' list"
"Create a Jira issue for this bug report"

# 日历和会议
"Create a calendar event for next Monday"
"Find all meetings scheduled for tomorrow"
"Send a calendar invite to the team"
```

**运行模式**:
- **Agentic 模式**: 提供 14 个元工具，在聊天中直接发现、启用和执行操作
- **Classic 模式**: 将配置的操作暴露为专用工具

---

#### postiz - 社交媒体自动化

**功能**: 支持 28+ 平台的社交媒体自动化 CLI，用于发布、管理和分析

**安装**:
```bash
/plugin install postiz@claude-plugins-official
```

**支持平台**: X (Twitter)、LinkedIn、Reddit、YouTube、TikTok、Instagram、Pinterest 等 28+ 平台

**功能特性**:
- 自动发布和定时帖子
- 管理平台集成
- 上传媒体文件
- 跟踪分析数据
- 多平台统一管理

**使用场景**:
- 跨平台内容发布 - 一次创作，多平台分发
- 社交媒体运营自动化 - 定时发布，节省时间
- 内容日历管理 - 规划和排期内容
- 数据分析和报告 - 追踪各平台表现
- 社交媒体营销活动 - 新品发布、促销推广
- 个人品牌建设 - 维护多平台一致性

**使用案例**:
```bash
# 发布内容
"Post this article to LinkedIn and Twitter"
"Schedule a post for next Monday at 9 AM"
"Publish this content across all my social platforms"

# 多平台发布
"Post this announcement to LinkedIn, Twitter, and Facebook"
"Share this blog post on all my professional networks"
"Cross-post this video to YouTube, TikTok, and Instagram Reels"

# 定时发布
"Schedule product launch posts for 10 AM across all platforms"
"Queue up this week's content calendar"
"Set up recurring posts for the marketing campaign"

# 媒体管理
"Upload this video to YouTube and TikTok"
"Attach this image to my Instagram post"
"Create a thumbnail for my YouTube video"

# 分析和报告
"Show me engagement analytics for last week"
"Compare performance across platforms"
"Generate a monthly social media report"
"Which platform has the best engagement rate?"
```

**前置要求**:
- Postiz 账户（https://postiz.com）
- 已连接的社交媒体账户

**官方文档**: https://postiz.com/agent

---

#### remember - 持续内存

**功能**: 为 Claude Code 提供持久化记忆，自动保存和压缩会话

**安装**:
```bash
/plugin install remember@claude-plugins-official
```

**核心特性**:
- 自动会话持久化，无需手动触发
- 分层压缩：原始对话 → 一行摘要 → 日报 → 周报
- 三个 Hook：SessionStart 加载记忆、UserPromptSubmit 注入时间戳、PostToolUse 自动保存

**配置选项**:
| 配置项 | 默认值 | 说明 |
|--------|--------|------|
| `data_dir` | `.remember` | 输出文件位置 |
| `cooldowns.save_seconds` | 120 | 保存间隔秒数 |
| `cooldowns.ndc_seconds` | 3600 | 压缩间隔（每小时） |
| `thresholds.min_human_messages` | 3 | 保存前最小消息数 |
| `thresholds.delta_lines_trigger` | 50 | 触发自动保存的行数 |
| `timezone` | UTC | 时间戳和日期边界 |

**使用场景**:
- 跨会话保持上下文 - 无需每次重新解释项目背景
- 项目历史追踪 - 记录关键决策和变更
- 工作进度记录 - 自动保存开发进度
- 团队协作交接 - 创建会话交接笔记
- 长期项目维护 - 保持项目知识的连续性
- 学习笔记积累 - 自动整理学习内容

**使用案例**:
```bash
# 手动创建交接笔记
/remember
"Today we implemented the authentication system using JWT. Key decisions:
- Access tokens expire in 15 minutes
- Refresh tokens stored in httpOnly cookies
- Rate limiting set to 100 requests/minute"

# 查看保存的记忆
"Show me what we worked on last week"
"Recall our discussion about the database schema"
"What decisions did we make about the API design?"

# 项目上下文
"Remember that our project uses React 18 with TypeScript"
"Save this: the production database is PostgreSQL 15"
"Note that we decided to use Redis for caching"

# 学习笔记
"Remember: the difference between PUT and PATCH is..."
"Save this snippet for later reference"

# 自动记忆
# 会话会自动保存，下次启动时自动加载
# 无需手动操作，系统自动管理
```

**工作原理**:
1. 工具使用触发 `save-session.sh`
2. Python 提取内容，Haiku 生成摘要
3. 每小时压缩生成日报
4. 每日合并生成周报和归档
5. 会话启动时自动加载所有记忆

**前置要求**:
- Python 3.9+
- Claude CLI with Haiku access
- Bash 4+
- 禁用 Claude Code 的自动压缩

---

#### searchfit-seo - SEO 工具包

**功能**: 免费 AI 驱动的 SEO 工具包，用于网站审计、内容策略和优化

**安装**:
```bash
/plugin install searchfit-seo@claude-plugins-official
```

**功能特性**:
- 网站审计 - 全面的 SEO 健康检查
- 内容策略规划 - AI 驱动的内容建议
- 页面优化建议 - 具体的改进措施
- Schema 标记生成 - 结构化数据代码
- 关键词聚类 - 自动分组和策略
- AI 可见性追踪 - 监控搜索引擎表现

**使用场景**:
- 网站 SEO 审计 - 发现技术问题和优化机会
- 关键词研究和策略 - 制定内容计划
- 内容优化 - 提升现有页面排名
- 技术 SEO 检查 - 修复爬虫和索引问题
- 竞争对手分析 - 了解竞争格局
- 本地 SEO 优化 - 优化本地业务展示

**使用案例**:
```bash
# 网站 SEO 审计
"Audit my website for SEO issues"
"Check the technical SEO of example.com"
"Run a comprehensive SEO audit on my e-commerce site"
"Find and fix broken links on my website"

# 关键词研究
"Generate keywords for my product page about running shoes"
"Find long-tail keywords for my blog about cooking"
"Cluster these keywords by search intent"
"What keywords does my competitor rank for?"

# 内容优化
"Optimize this page for the keyword 'best laptops'"
"Suggest improvements for my homepage meta description"
"Write SEO-optimized title tags for these pages"
"Create an SEO content brief for 'how to learn Python'"

# 结构化数据
"Create schema markup for my product pages"
"Generate FAQ schema for this content"
"Add local business schema to my contact page"
"Create article schema for my blog posts"

# 技术 SEO
"Check my site's Core Web Vitals"
"Analyze my robots.txt and sitemap.xml"
"Find pages with missing meta descriptions"
"Identify pages with duplicate content"
```

**官方文档**: https://searchfit.ai

---

### 🎬 媒体与内容类

#### cloudinary - Cloudinary 媒体管理

**功能**: 直接集成 Cloudinary 进行图片/视频资产管理、转换和优化

**安装**:
```bash
/plugin install cloudinary@claude-plugins-official
```

**功能特性**:
- 资产管理 - 上传、组织、搜索媒体文件
- 图片和视频转换 - 实时调整尺寸、格式、质量
- 媒体优化 - 自动压缩，保持视觉质量
- 自然语言操作 - 用自然语言描述即可执行
- CDN 集成 - 全球快速分发
- AI 功能 - 智能裁剪、内容识别、自动标记

**使用场景**:
- 电商网站图片管理和优化
- 博客和内容平台的媒体处理
- 移动应用的图片适配
- 视频转码和流媒体处理
- 自动生成缩略图和响应式图片
- 品牌资产管理

**使用案例**:
```bash
# 资产上传和管理
"Upload this image to Cloudinary and tag it as 'hero'"
"List all images in my media library uploaded this week"
"Delete all unused images from last month"

# 图片转换
"Resize this image to 800x600 pixels"
"Create a circular crop of this profile photo"
"Apply a blur effect to the background"
"Generate a thumbnail version of this image"
"Convert this PNG to WebP format for better compression"

# 视频处理
"Convert this video to MP4 format"
"Generate a poster image from the video at 5 seconds"
"Create a GIF from this video clip"
"Extract audio from this video file"

# 优化和交付
"Optimize this image for web without losing quality"
"Generate responsive image URLs for different screen sizes"
"Apply lazy loading to my image gallery"

# 搜索和组织
"Find all images tagged 'product'"
"Organize my media by upload date"
"Search for images containing 'logo'"
```

**配置选项**:
- `CLOUDINARY_URL`: 环境变量，包含 API 密钥和云名称
- 可配置上传预设、文件夹结构、命名规则

**前置要求**:
- Cloudinary 账户（免费层可用）
- API 凭据（从 Dashboard 获取）

**官方文档**: https://cloudinary.com/documentation

---

#### wordpress.com - WordPress 站点管理

**功能**: 使用 Claude Code 创建、编辑和管理 WordPress 站点

**安装**:
```bash
/plugin install wordpress.com@claude-plugins-official
```

**功能特性**:
- 在 WordPress Studio 中创建和编辑站点
- 部署更改到 WordPress.com 托管平台
- 自然语言站点管理
- 主题和插件配置
- 内容创建和编辑
- 媒体库管理

**使用场景**:
- 创建新 WordPress 站点 - 博客、企业站、电商
- 编辑站点内容 - 页面、文章、自定义内容
- 部署更改 - 从本地推送到生产环境
- 站点配置管理 - 主题、插件、设置
- 多站点管理 - 管理多个 WordPress 实例

**使用案例**:
```bash
# 站点创建
"Create a new WordPress site for my portfolio"
"Set up a blog with a news theme"
"Create an e-commerce site with WooCommerce"

# 内容管理
"Add a new page called 'About Us'"
"Update the homepage content with my latest info"
"Create a blog post about my recent project"
"Add a contact form to the contact page"

# 主题和设计
"Change the theme to a more modern look"
"Customize the header and footer"
"Add a featured image to my latest post"

# 插件和功能
"Install the SEO plugin"
"Set up Google Analytics tracking"
"Add social sharing buttons to posts"

# 部署和发布
"Deploy my changes to WordPress.com"
"Push the latest updates to production"
"Preview changes before going live"
```

**前置要求**:
- WordPress.com 账户
- WordPress Studio（本地开发环境）

**官方文档**: https://developer.wordpress.com/wordpress-com-claude-code-plugin/

---

#### flint - Flint AI 网站构建器

**功能**: 通过自然对话构建和管理网站，无需编写代码

**安装**:
```bash
/plugin install flint@claude-plugins-official
```

**功能特性**:
- AI 驱动的网站构建，支持响应式设计
- 自然语言交互，描述即可创建
- 快速原型开发，分钟级上线
- SEO 友好的网站结构
- 自定义域名绑定
- 实时预览和编辑

**使用场景**:
- 快速创建个人或企业网站
- 产品落地页（Landing Page）设计
- 作品集/简历网站搭建
- 活动/活动宣传页面
- 网站内容更新和维护
- 设计迭代和 A/B 测试页面

**使用案例**:
```bash
# 创建网站
"Build a landing page for my SaaS startup with pricing section"
"Create a portfolio website for my photography work"
"Design a product showcase page for my new app"

# 编辑和优化
"Add a contact form to the homepage"
"Change the hero section image to something more professional"
"Add a testimonials section with customer reviews"
"Create a pricing table with 3 tiers"

# 功能扩展
"Add a blog section to my website"
"Integrate a newsletter signup form"
"Create an FAQ accordion section"

# SEO 和发布
"Optimize the page for search engines"
"Add meta tags for better SEO"
"Publish the website and share the link"
```

**前置要求**:
- Flint 账户（https://www.tryflint.com）
- 网站构建项目初始化

**官方文档**: https://www.tryflint.com/docs/claude-code-plugin

---

### 🤖 数据与 AI 类

#### fiftyone - 数据集与计算机视觉

**功能**: 构建高质量数据集和计算机视觉模型的开发者工具

**安装**:
```bash
/plugin install fiftyone@claude-plugins-official
```

**功能特性**:
- 数据集可视化 - 交互式浏览图像和标注
- 模型分析 - 评估和理解模型预测
- 重复数据检测 - 清理冗余数据
- 推理运行 - 在数据集上执行模型
- 预测评估 - 计算精度、召回等指标
- 自定义插件开发 - 扩展功能

**支持任务类型**:
- 目标检测（Object Detection）
- 图像分类（Image Classification）
- 语义分割（Semantic Segmentation）
- 实例分割（Instance Segmentation）
- 关键点检测（Keypoint Detection）

**使用场景**:
- 计算机视觉项目开发 - 从数据准备到模型评估
- 数据集质量管理 - 发现标注错误和数据问题
- 模型性能评估 - 对比不同模型版本
- 数据标注工作流 - 与标注工具集成
- ML 管道集成 - CI/CD 中的模型验证

**使用案例**:
```bash
# 数据集加载和管理
"Load my image dataset from /path/to/images"
"Find duplicate images in my dataset"
"Visualize the ground truth labels"
"Export my dataset to COCO format"

# 模型推理和分析
"Run inference on my test set using this model"
"Evaluate model predictions against ground truth"
"Compare two model versions side by side"
"Show me the confusion matrix"

# 数据质量检查
"Find annotation errors in my dataset"
"Check for label inconsistencies"
"Identify outliers in my image collection"
"Find images with missing annotations"

# 可视化和探索
"Visualize embeddings for my dataset"
"Show similar images to this one"
"Create a histogram of bounding box sizes"
```

**前置要求**:
- Python 3.8+
- FiftyOne 库安装

**官方文档**: https://docs.voxel51.com/

---

#### brightdata-plugin - 网页抓取工具

**功能**: 网页抓取、Google 搜索、结构化数据提取

**安装**:
```bash
/plugin install brightdata-plugin@claude-plugins-official
```

**功能特性**:
- 网页抓取 - 支持机器人检测和 CAPTCHA 自动绕过
- Google 搜索 - 返回结构化 JSON 结果
- 40+ 预配置网站 - Amazon、LinkedIn、Instagram 等数据提取
- 60+ MCP 工具编排 - 自动化数据采集流程
- 7 个专业技能 - 网页抓取、数据转换等

**支持的数据源**:
- 电商平台：Amazon、eBay、AliExpress
- 社交媒体：LinkedIn、Instagram、Twitter/X
- 搜索引擎：Google、Bing
- 房地产：Zillow、Realtor
- 其他：新闻网站、论坛、评论平台

**使用场景**:
- 网页数据抓取 - 批量采集公开网页数据
- 市场研究 - 行业趋势和竞品分析
- 竞争对手分析 - 价格、产品、评论监控
- 价格监控 - 电商价格追踪和比较
- 潜在客户开发 - 从 LinkedIn 等平台获取联系人
- 品牌监控 - 追踪品牌提及和声誉

**使用案例**:
```bash
# 电商数据抓取
"Scrape product listings from Amazon for 'wireless headphones'"
"Get pricing data for these ASINs from Amazon"
"Extract product reviews from this eBay listing"

# 搜索引擎结果
"Search Google for 'AI trends 2025' and get top 10 results"
"Find all mentions of my brand in Google News"
"Get search results for competitor keywords"

# 社交媒体数据
"Extract LinkedIn profiles matching these criteria"
"Scrape Instagram posts from this hashtag"
"Get Twitter/X user profiles and recent tweets"

# 结构化数据提取
"Extract contact info from these company pages"
"Scrape job listings from Indeed"
"Get real estate listings from Zillow"

# 自动化流程
"Set up daily price monitoring for these products"
"Create a pipeline to collect competitor data weekly"
```

**前置要求**:
- Bright Data 账户
- API 凭据配置

**官方文档**: https://docs.brightdata.com

---

#### nimble - Web 数据工具包

**功能**: 企业级网页数据采集工具包，支持搜索、提取、映射、爬取

**安装**:
```bash
/plugin install nimble@claude-plugins-official
```

**功能特性**:
- 网页搜索 - 搜索引擎结果获取
- 数据提取 - 智能网页内容解析
- 网站映射 - 自动发现网站结构
- 网页爬取 - 大规模数据采集
- 结构化数据代理 - 自动转换为结构化格式
- 反爬虫绕过 - 处理验证码和机器人检测

**使用场景**:
- 网页数据采集 - 从任意网站获取数据
- API 数据集成 - 将网页转为 API 数据
- 市场情报收集 - 自动化竞争分析
- 数据管道构建 - 建立持续数据流
- 价格情报 - 电商价格追踪
- 内容聚合 - 新闻、博客内容收集

**使用案例**:
```bash
# 网页搜索
"Search the web for product reviews of iPhone 15"
"Find articles about machine learning published this week"
"Search for job postings matching 'Python developer'"

# 数据提取
"Extract all product names and prices from this page"
"Get structured data from this e-commerce category page"
"Parse the contact information from this company website"

# 网站爬取
"Crawl this website for all product pages"
"Scrape the entire blog section of this site"
"Get all PDF documents from this domain"

# 网站映射
"Map the entire site structure"
"Find all pages under /products/"
"Discover all API endpoints on this website"

# 自动化数据管道
"Set up a weekly data collection for these URLs"
"Create a monitoring job for price changes"
"Build a content aggregation pipeline"
```

**前置要求**:
- Nimble 账户（https://nimbleway.com）
- API 密钥配置

**官方文档**: https://docs.nimbleway.com/integrations/agent-skills/plugin-installation

---

### 🗺️ 地理位置服务

#### amazon-location-service - Amazon 位置服务

**功能**: 添加地图、地点搜索、地理编码、路由等地理空间功能

**安装**:
```bash
/plugin install amazon-location-service@claude-plugins-official
```

**功能特性**:
- 地图集成
- 地理编码（地址转坐标）
- 路由规划
- 地点搜索
- AWS 认证设置
- SDK 集成指南

**使用场景**:
- 构建位置感知应用
- 地址验证和标准化
- 路线规划和导航
- 附近地点搜索

**使用案例**:
```bash
# 地图功能
"Add a map to my React app"
"Display markers on a map for these locations"

# 地理编码
"Geocode this address to coordinates"
"Convert these coordinates to an address"

# 路由
"Calculate a route from point A to point B"
"Find the nearest store to this location"

# 地点搜索
"Search for restaurants near this location"
"Find all coffee shops within 5km"
```

**触发短语**:
- "add a map"
- "geocode an address"
- "calculate a route"
- "location-aware app"
- "Amazon Location Service"
- "places search"

---

### 🧪 开发测试工具

#### fakechat - 本地聊天测试

**功能**: 本地 Web 聊天用于测试通知流程，无需令牌或第三方服务

**安装**:
```bash
/plugin install fakechat@claude-plugins-official
```

**功能特性**:
- 本地运行，无外部依赖
- 无需令牌配置
- 无需访问控制
- 测试通知流程

**使用场景**:
- 测试聊天集成
- 开发消息通知功能
- 调试通信流程

**使用案例**:
```bash
# 测试通知
"Test my notification system"
"Send a test message to fakechat"

# 开发调试
"Debug my message formatting"
"Verify webhook integration"
```

---

### 🚚 物流与商业

#### voila-api - 物流 API 集成

**功能**: Voila API 完整指南，涵盖发货、追踪、定价等

**安装**:
```bash
/plugin install voila-api@claude-plugins-official
```

**功能特性**:
- 发货创建（手动/智能发货）
- 实时追踪
- 详细历史记录
- 货运清单
- 收集管理
- Webhook 集成
- 第三方集成（Sorted、Peoplevox、Mintsoft、Veeqo、JD）

**API 基础 URL**: `https://app.heyvoila.io`

**使用场景**:
- 物流系统开发
- 发货自动化
- 订单追踪集成
- 仓库管理集成

**使用案例**:
```bash
# 发货管理
"Create a shipment for this order"
"Get shipping rates for this package"

# 追踪
"Track shipment #12345"
"Get delivery status updates"

# 集成
"Set up webhook for shipment events"
"Connect to Peoplevox warehouse system"
```

---

#### opsera-devsecops - DevSecOps 平台

**功能**: AI 驱动的架构分析、安全扫描、合规审计

**安装**:
```bash
/plugin install opsera-devsecops@claude-plugins-official
```

**功能特性**:
- 架构分析
- 安全扫描
- 合规审计
- SQL 安全检查
- 免费试用

**使用场景**:
- 代码安全审计
- 架构评估
- 合规性检查
- SQL 注入防护

**使用案例**:
```bash
# 安全扫描
"Scan my codebase for vulnerabilities"
"Run a security audit on this project"

# 架构分析
"Analyze my application architecture"
"Check for security anti-patterns"

# 合规
"Verify PCI DSS compliance"
"Check GDPR requirements"
```

**官方文档**: https://opsera.ai/agents

---

### 📢 广告管理

#### adspirer-ads-agent - 跨平台广告管理

**功能**: 管理 Google Ads、Meta Ads、TikTok Ads、LinkedIn Ads 的跨平台工具

**安装**:
```bash
/plugin install adspirer-ads-agent@claude-plugins-official
```

**功能特性**:
- 91 个专业工具
- 关键词研究
- 广告系列创建
- 效果分析
- 预算优化

**支持平台**:
- Google Ads
- Meta Ads (Facebook/Instagram)
- TikTok Ads
- LinkedIn Ads

**使用场景**:
- 广告系列创建和管理
- 关键词研究和优化
- 效果监控和报告
- 跨平台广告协调

**使用案例**:
```bash
# 广告系列管理
"Create a new Google Ads campaign for my product"
"Set up a Facebook ad with this targeting"

# 关键词研究
"Find high-value keywords for my business"
"Analyze competitor keywords"

# 效果分析
"Show me ad performance for last month"
"Compare ROI across platforms"

# 预算优化
"Optimize my ad spend"
"Suggest budget allocation across campaigns"
```

**官方文档**: https://www.adspirer.com

---

#### spotify-ads-api - Spotify 广告管理

**功能**: 通过自然语言管理 Spotify 广告系列

**安装**:
```bash
/plugin install spotify-ads-api@claude-plugins-official
```

**命令列表**:
| 命令 | 功能 |
|------|------|
| `/spotify-ads-api:campaigns` | 创建、列出、获取、更新、暂停广告系列 |
| `/spotify-ads-api:ads` | 管理广告组和单个广告 |
| `/spotify-ads-api:build-campaign` | 从自然语言描述生成完整广告层级 |
| `/spotify-ads-api:report` | 拉取汇总指标、受众洞察、CSV 报告 |
| `/spotify-ads-api:assets` | 上传、列出、管理创意素材 |
| `/spotify-ads-api:dashboard` | 活跃广告系列快速概览 |

**认证方式**:
- OAuth 2.0（推荐，自动令牌刷新）
- Manual OAuth（备选）
- Direct Token（传统模式，约 1 小时有效期）

**使用场景**:
- 创建 Spotify 广告系列
- 管理广告素材
- 效果报告分析
- 受众定位

**使用案例**:
```bash
# 广告系列创建
"Create a campaign called Summer Sale with a reach objective"
"Build a full campaign for my new product launch"

# 广告管理
"List all my active ads"
"Update the targeting for this ad set"

# 报告
"Show me impressions, spend, and clicks for all campaigns last month"
"Generate a CSV report of daily spend by campaign for January"

# 素材管理
"Upload this audio file as an ad asset"
"List all my creative assets"
```

**前置要求**:
- Claude Code CLI
- Spotify Developer 账户（已启用广告的应用）
- 广告账户 ID

---

## 📖 快速参考表

### 🎯 按用途推荐

| 用途 | 推荐插件 |
|------|----------|
| **代码审查** | code-review, coderabbit, pr-review-toolkit, optibot |
| **安全扫描** | security-guidance, semgrep, sonarqube, aikido |
| **Git 工作流** | commit-commands, github, gitlab |
| **项目管理** | asana, linear, atlassian, notion |
| **客户支持** | intercom, slack |
| **内容管理** | box, notion |
| **会议协作** | circleback |
| **法律合规** | legalzoom |
| **数据库** | mongodb, firebase, supabase, prisma, pinecone, neon, planetscale, cockroachdb, azure-cosmos-db-assistant |
| **金融数据** | bigdata-com |
| **AI 记忆/RAG** | goodmem, pinecone |
| **AWS 数据库** | databases-on-aws |
| **云部署** | vercel, railway, cloudflare, azure-skills |
| **前端开发** | frontend-design, figma, expo |
| **API 开发** | postman, stripe |
| **测试** | playwright, stagehand |
| **监控** | sentry, amplitude, posthog |
| **消息通讯** | slack, discord, telegram |
| **学习模式** | explanatory-output-style, learning-output-style |
| **应用集成** | zapier |
| **社交媒体** | postiz |
| **SEO优化** | searchfit-seo |
| **媒体管理** | cloudinary |
| **网站构建** | wordpress.com, flint |
| **数据集/CV** | fiftyone |
| **网页抓取** | brightdata-plugin, nimble |
| **持续记忆** | remember |
| **地理位置** | amazon-location-service |
| **物流管理** | voila-api |
| **DevSecOps** | opsera-devsecops |
| **广告管理** | adspirer-ads-agent, spotify-ads-api |

### ⚡ 按触发方式分类

| 触发方式 | 插件示例 |
|----------|----------|
| **自动 Hook** | security-guidance, explanatory-output-style, learning-output-style, hookify, ralph-loop |
| **命令触发** | /commit, /code-review, /feature-dev, /review-pr, /create-plugin |
| **Agent 触发** | code-simplifier |
| **Skill 加载** | skill-creator, frontend-design, mcp-server-dev |
| **MCP 服务** | github, mongodb, sentry, slack, telegram |

---

## 🔗 参考资源

- **官方插件仓库**: https://github.com/anthropics/claude-plugins-official
- **marketplace.json**: https://raw.githubusercontent.com/anthropics/claude-plugins-official/main/.claude-plugin/marketplace.json
- **官方文档**: https://code.claude.com/docs/en/plugins
- **插件提交**: https://clau.de/plugin-directory-submission

---

*文档更新时间: 2026-04-17*
*插件总数: 143 个*
