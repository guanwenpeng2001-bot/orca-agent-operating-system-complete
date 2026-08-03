# 智能体资产目录

本目录是未来智能体蓝图可引用的本机能力摘要，不代表安装、登录、授权或启用任何能力。信息仅来自用户提供的“智能体 CLI・模型能力与参数总览”截图，核对日期：2026-08-03（Asia/Shanghai）。

## `agent.codex`

- **名称**：Codex（Desktop 内置）
- **版本**：截图未显示
- **运行/接入状态**：当前默认 GPT-5.6 Sol，Priority 服务层。
- **默认模型**：GPT-5.6 Sol。
- **可用模型概览**：GPT-5.6 Sol、GPT-5.6 Terra、GPT-5.6 Luna，以及截图列出的 GPT-5 系列与 Codex Spark 等。
- **可设思考强度**：none、low、medium、high、xhigh、max、ultra。
- **上下文能力**：GPT-5.6：约 1,050,000 输入 / 128,000 输出。
- **可配置参数概览**：模型、模型思考强度、计划思考强度、详细度、推理摘要、上下文窗口、自动上下文限制、服务层、模型提供方与连接参数。
- **适合蓝图/角色**：总控协调者、架构顾问、专业协调者、实施者、审查者、测试者。

## `agent.claude-code`

- **名称**：Claude Code
- **版本**：v2.1.220
- **运行/接入状态**：未固定模型；Claude Max 已登录。
- **默认模型**：模型默认 / auto。
- **可用模型概览**：Claude Fable 5、Claude Opus 5、Claude Sonnet 5、Claude Haiku 4.5。
- **可设思考强度**：low、medium、high、xhigh、max。
- **上下文能力**：Fable / Opus / Sonnet 5 约 1M / 128K；Haiku 4.5 约 200K / 64K。
- **可配置参数概览**：模型、思考强度、回退模型、预算、Beta 能力、压缩上下文等。
- **适合蓝图/角色**：架构顾问、复杂实施者、代码审查者、总控顾问。

## `agent.openclaude`

- **名称**：OpenClaude
- **版本**：v0.27.0
- **运行/接入状态**：DeepSeek API 已配置。
- **默认模型**：DeepSeek V4 Flash。
- **可用模型概览**：DeepSeek V4 Flash、DeepSeek V4 Pro、DeepSeek Chat、DeepSeek Reasoner。
- **可设思考强度**：low、medium、high、xhigh、max。
- **上下文能力**：DeepSeek V4 约 1M / 384K。
- **可配置参数概览**：模型、思考强度、回退模型、预算、轮次、服务地址、API 密钥与连接设置。
- **适合蓝图/角色**：实施者、调研助手、测试助手、轻量协调者。

## `agent.opencode`

- **名称**：OpenCode
- **版本**：v1.18.11
- **运行/接入状态**：未固定 variant；主模型与 small_model 均指向 DeepSeek V4 Flash。
- **默认模型**：deepseek/deepseek-v4-flash。
- **可用模型概览**：DeepSeek V4 Flash、DeepSeek V4 Pro、DeepSeek Chat、DeepSeek Reasoner。
- **可设思考强度**：high、max（截图说明 Chat 非推理、Reasoner 为推理）。
- **上下文能力**：四项均约 1M / 384K。
- **可配置参数概览**：模型、small_model、variants、推理强度、thinking 配置、请求头/请求体、模型 ID、服务地址、超时。
- **适合蓝图/角色**：后端实施者、脚本型任务执行者、测试者。

## `agent.pi`

- **名称**：Pi
- **版本**：v0.8.30
- **运行/接入状态**：未固定模型；DeepSeek 目录已载入。
- **默认模型**：截图未显示。
- **可用模型概览**：DeepSeek V4 Flash、DeepSeek V4 Pro。
- **可设思考强度**：off、minimal、low、medium、high、max。
- **上下文能力**：两项均约 1M / 384K。
- **可配置参数概览**：提供方、模型目录、模型、思考、默认思考等级、思考预算、压缩与重试等。
- **适合蓝图/角色**：轻量调研、任务分解辅助、测试辅助。

## `agent.github-copilot-cli`

- **名称**：GitHub Copilot CLI
- **版本**：v1.0.73
- **运行/接入状态**：未保存固定模型配置；本地实际默认显示为 Claude Haiku 4.5。
- **默认模型**：Auto（自动路由）。
- **可用模型概览**：Auto、Claude Sonnet 4.6、Claude Haiku 4.5、GPT-5.4、GPT-5.3 Codex、Gemini 3.1 Pro、Gemini 3.5/3.6 Flash、Mai-Codex 等截图列项。
- **可设思考强度**：none、minimal、low、medium、high、xhigh、max。
- **上下文能力**：随账户和模型选择；截图标注 Claude 4.6 / Gemini 3.x 最大约 1M。
- **可配置参数概览**：模型、思考强度、模型目录、长上下文摘要、实验性能力、子智能体、BYOK 提供方/服务地址/密钥。
- **适合蓝图/角色**：代码实施者、代码审查者、测试者、GitHub 协作助手。

## `agent.reasonix`

- **名称**：Reasonix
- **版本**：v1.19.1
- **运行/接入状态**：完全访问已启用；Flash 已实际调用成功。
- **默认模型**：DeepSeek V4 Flash。
- **可用模型概览**：DeepSeek V4 Flash。
- **可设思考强度**：disabled、low、high、max。
- **上下文能力**：约 1M / 384K。
- **可配置参数概览**：模型、思考强度、最大步骤、温度、上下文窗口、软压缩比例、工具结果比例、压缩策略、服务地址与账户设置。
- **适合蓝图/角色**：多步骤实施者、测试执行者、调试助手。

## `agent.cursor-agent`

- **名称**：Cursor Agent
- **版本**：截图未显示
- **运行/接入状态**：当前为 Auto / current / default。
- **默认模型**：Auto。
- **可用模型概览**：截图显示 30 个模型变体，Auto 覆盖更多模型目录；包括 GPT、Claude、Gemini、Grok、Kimi 与 Composer 等系列。
- **可设思考强度**：none、minimal、low、medium、high、xhigh、max；部分模型另有 Fast / Thinking。
- **上下文能力**：由模型与模式决定；截图列出多款模型约 1M 上下文。
- **可配置参数概览**：模型/模式、自动选择、上下文、思考强度、快速模式与模型专属选项。
- **适合蓝图/角色**：前端实施者、全栈实施者、代码审查者、快速原型助手。

## `agent.grok-build`

- **名称**：Grok Build
- **版本**：v0.21.18
- **运行/接入状态**：运行方 user ID 已配置。
- **默认模型**：Grok 4.5。
- **可用模型概览**：Grok 4.5（订阅模型）。
- **可设思考强度**：low、medium、high。
- **上下文能力**：约 500,000 输入；输出上限截图未公开。
- **可配置参数概览**：模型、思考强度、温度、top_p、最大补全、自动压缩阈值、服务地址、请求头、重试与空闲超时。
- **适合蓝图/角色**：原型实施者、产品探索助手、独立问题求解助手。

## `agent.antigravity`

- **名称**：Antigravity
- **版本**：v1.1.9
- **运行/接入状态**：本地实际目录加载。
- **默认模型**：Gemini 3.6 Flash High。
- **可用模型概览**：Gemini 3.6/3.5 Flash、Gemini 3.1 Pro、Claude Sonnet 4.6、Claude Opus 4.6、GPT-OSS-120B 等截图列项。
- **可设思考强度**：low、medium、high；部分模型不显示同一档位。
- **上下文能力**：Gemini 3.x 约 1,048,576 / 65,536；Sonnet 4.6 约 1M / 64K；Opus 4.6 约 1M / 128K；GPT-OSS-120B 约 131,072 / 131,072。
- **可配置参数概览**：模型、思考强度、最大输出、上下文压缩策略及模型专属配置。
- **适合蓝图/角色**：多模型评估、架构/调研顾问、实施者、审查者。

## 资料来源

用户提供的本机智能体与模型概览截图；核对日期：2026-08-03（Asia/Shanghai）。本目录不推断截图未展示的账户、权限、安装、登录或外部连接状态。
