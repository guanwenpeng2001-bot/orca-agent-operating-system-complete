# 模型资产目录

> 这是智能体蓝图选型用的参考目录，不会安装、登录、配置或调用任何模型。资料仅来自用户提供的本机“智能体 CLI・模型能力与参数总览”截图，核对日期为 2026-08-03（Asia/Shanghai）。同一模型在不同智能体中的订阅、额度、上下文和参数支持可能不同；未在截图中明确显示的信息不作补充。

## 使用方式

- 能力包和智能体蓝图通过稳定 ID 引用本目录中的模型条目。
- “可通过智能体调用”只表示截图中该智能体列出了该模型或该模型族，不表示当前账号一定拥有额度。
- “适合角色”是为后续编排提供的选型建议，不是模型厂商承诺。

| ID | 名称 / 截图可见模型标识 | 可通过哪些智能体调用 | 思考强度 | 上下文能力（截图可见时） | 参数兼容性概览 | 截图可见价格 / 订阅说明 | 适合角色类型 |
|---|---|---|---|---|---|---|---|
| `model.openai.gpt-5-6-sol` | GPT-5.6 Sol | Codex | none、low、medium、high、xhigh、max | GPT-5.6：1,050,000 / 128,000 | model、reasoning effort、plan mode、verbosity、context window、service tier 等 | $5 / $30 / 1M（输入 / 输出） | 总控协调、架构、复杂实施、全局审查 |
| `model.openai.gpt-5-6-terra` | GPT-5.6 Terra | Codex、Cursor Agent | 同上；Cursor 显示 none 至 max | GPT-5.6：1,050,000 / 128,000（Codex 行） | Codex 参数同上；Cursor 可选 model / auto / context / effort | $2.5 / $15 / 1M（Codex 截图） | 专业协调、后端实施、集成审查 |
| `model.openai.gpt-luna` | GPT Luna | Codex | none、low、medium、high、xhigh、max | 未单列 | Codex 参数同上 | $1 / $6 / 1M | 常规实施、调研整理、测试辅助 |
| `model.openai.gpt-5-5` | GPT-5.5 | Codex、Cursor Agent | Codex：none 至 max；Cursor：none 至 max | 未单列 | Codex / Cursor 均列出模型、上下文和思考相关参数 | 截图未显示明确价格 | 架构辅助、实现、审查 |
| `model.openai.gpt-5-4` | GPT-5.4 | Codex、GitHub Copilot CLI、Cursor Agent | Codex：none 至 max；Copilot：none、minimal、low、medium、high、max；Cursor：none 至 max | Copilot 截图：宿主决定；支持模型可选上下文 | 各宿主参数不同；Copilot 支持 model、effort、context、agent 等 | Codex / Copilot 显示为订阅或额度可用，未列单价 | 实施、代码审查、任务协调 |
| `model.openai.gpt-5-4-mini` | GPT-5.4 mini | Codex、Cursor Agent | Codex：none 至 max；Cursor：none 至 max | 未单列 | 宿主相关的模型、上下文、思考参数 | 截图未显示明确价格 | 快速实施、测试辅助、文档整理 |
| `model.openai.gpt-5-4-nano` | GPT-5.4 nano | Codex、Cursor Agent | Codex：none 至 max；Cursor：none 至 max | 未单列 | 宿主相关的模型、上下文、思考参数 | 截图未显示明确价格 | 轻量检查、重复性整理、小任务 |
| `model.openai.gpt-5-3-codex` | GPT-5.3 Codex / GPT-5.3 Codex Spark | Codex、GitHub Copilot CLI、Cursor Agent | Codex：none 至 max；Copilot：none、minimal、low、medium、high、max；Cursor：none 至 max | Copilot 截图：宿主决定 | 以各智能体暴露的 model / effort / context 参数为准 | 截图显示订阅或额度标识，未列单价 | 代码实施、重构、代码审查 |
| `model.anthropic.claude-opus` | Claude Opus 5、Claude Opus 4.8 | Claude Code、GitHub Copilot CLI、Cursor Agent | Claude Code：low、medium、high、xhigh、max；Copilot / Cursor：宿主可选档位 | Claude Code：Fable / Opus / Sonnet 1M / 128K | Claude Code：model、effort、fallback、预算、compact；Copilot / Cursor 为宿主参数 | Claude Code 截图：Opus 5 $5 / $25 / 1M | 总控、架构、复杂审查、关键决策 |
| `model.anthropic.claude-sonnet` | Claude Sonnet 5、Claude Sonnet 4.6 | Claude Code、GitHub Copilot CLI、Cursor Agent | Claude Code：low、medium、high、xhigh、max；Copilot / Cursor：宿主可选档位 | Claude Code：1M / 128K（Sonnet 5） | 同上 | Claude Code 截图：Sonnet 5 $2 / $10 / 1M；Copilot 显示订阅 / AI credits | 专业协调、实施、审查、技术调研 |
| `model.anthropic.claude-haiku` | Claude Haiku 4.5 | Claude Code、GitHub Copilot CLI | Claude Code：low、medium、high、xhigh、max；Copilot：none 至 max | Claude Code：200K / 64K | Claude Code / Copilot 宿主参数 | Claude Code 截图：$1 / $5 / 1M；Copilot 显示订阅 / AI credits | 快速分类、测试辅助、文档与小任务 |
| `model.anthropic.claude-fable` | Claude Fable 5 | Claude Code | low、medium、high、xhigh、max | 1M / 128K | Claude Code：model、effort、fallback、预算、compact | $10 / $50 / 1M | 高难架构、复杂全局推理 |
| `model.deepseek.v4-flash` | DeepSeek V4 Flash | OpenClaude、OpenCode、Pi、Reasonix | OpenClaude：low 至 max；OpenCode：high、max；Pi：off、minimal、low、medium、high、max；Reasonix：disabled、low、high、max | 1M / 384K | 各宿主支持 model、effort / thinking、fallback、上下文等；以宿主为准 | 截图：$0.14 / $0.28 / 1M | 常规实施、调研、测试、快速协调 |
| `model.deepseek.v4-pro` | DeepSeek V4 Pro | OpenClaude、OpenCode、Pi | OpenClaude：low 至 max；OpenCode：high、max；Pi：off 至 max | 1M / 384K | 宿主相关的 model、effort / thinking、上下文参数 | 截图：$0.435 / $0.87 / 1M | 架构辅助、复杂实施、审查 |
| `model.deepseek.chat` | DeepSeek Chat | OpenClaude、OpenCode | OpenClaude：low 至 max；OpenCode：high、max | 未单列 | 宿主相关参数 | 截图：$0.14 / $0.28 / 1M | 需求澄清、文档、常规协作 |
| `model.deepseek.reasoner` | DeepSeek Reasoner | OpenClaude、OpenCode | OpenClaude：low 至 max；OpenCode：high、max | 未单列 | 截图说明其原生主要为 Thinking 开 / 关 | 截图：$0.14 / $0.28 / 1M | 推理、方案比较、问题诊断 |
| `model.google.gemini-3` | Gemini 3.1 Pro、Gemini 3.5 Flash、Gemini 3.6 Flash | GitHub Copilot CLI、Cursor Agent、Antigravity | Copilot：none、minimal、low、medium、high、max；Cursor：none 至 max；Antigravity：low、medium、high | Antigravity：Gemini 3.x 1,048,576 / 65,536；Copilot 截图说明部分模型最高约 1M | Copilot / Cursor / Antigravity 均由宿主暴露 model、effort、context 等参数 | Copilot：订阅 / AI credits；Antigravity：本地实测可用，未列单价 | 技术调研、长上下文分析、实施、审查 |
| `model.xai.grok-4-5` | Grok 4.5 | Cursor Agent、Grok Build | Cursor：none 至 max；Grok Build：low、medium、high | Grok Build：500,000 / 未公开 | Grok Build：model、reasoning effort、temperature、top-p、max completion、context window 等 | 截图未显示明确价格 | 架构、复杂实施、长上下文任务 |
| `model.moonshot.kimi-k3` | Kimi K3、Kimi K2.7 | Cursor Agent | none、minimal、low、medium、high、xhigh、max | 未单列 | Cursor：model / auto、context、effort、fast 相关参数 | 截图未显示明确价格 | 实施、调研、审查辅助 |
| `model.zhipu.glm-5` | GLM-5 | Cursor Agent | none、minimal、low、medium、high、xhigh、max | 未单列 | Cursor 宿主参数 | 截图未显示明确价格 | 实施、代码理解、审查辅助 |
| `model.alibaba.qwen-3-5` | Qwen 3.5 Flash | Cursor Agent | none、minimal、low、medium、high、xhigh、max | 未单列 | Cursor 宿主参数 | 截图未显示明确价格 | 快速实施、测试、文档整理 |
| `model.openai.gpt-oss-120b` | GPT-OSS-120B | Antigravity | low、medium、high | 131,072 / 131,072 | Antigravity：model、effort level、上下文相关参数 | 截图未显示明确价格 | 本地或自主模型实验、一般实施与测试 |
| `model.github.mai-codex` | MAI-Codex | GitHub Copilot CLI | none、minimal、low、medium、high、max | 宿主决定 | Copilot：model、effort、context、agent 等 | 订阅 / AI credits，未列单价 | GitHub 环境中的代码实施与审查 |
| `model.cursor.composer-1` | Composer 1 | Cursor Agent | none、minimal、low、medium、high、xhigh、max | 未单列 | Cursor：model / auto、context、effort、fast 相关参数 | 截图未显示明确价格 | Cursor 内的代码实施与协作 |

## 来源与边界

- 唯一来源：用户提供的两张本机总览截图；核对日期：2026-08-03（Asia/Shanghai）。
- 本目录以“模型族”去重；版本号、价格、可用性和上下文会随智能体宿主、订阅和账户变化。
- 未在截图中显示的模型 ID、许可证、安装方式、能力评测、定价和参数不在本目录中推断或补全。
