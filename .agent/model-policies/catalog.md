# 模型策略与降级规则

本策略只使用本机模型目录中出现的宿主/模型 ID；可用性由运行时验证，价格和上下文不在这里重新推断。选择顺序是：任务后果与跨模块复杂度优先，其次是证据质量、速度，最后才是成本。任何模型都不能替代质量门或人工批准。

## 总控与架构
`model-policy.program`：首选 `agent.codex + model.openai.gpt-5-6-sol + high`，回退 `agent.claude-code + model.anthropic.claude-opus + high`。用于跨模块决策、总集成和 main 审查；因其需处理长上下文与高后果决策。`model-policy.architecture` 同样以 Sol/high 为首选、Claude Sonnet/high 为回退；适合方案比较而非直接实现。首选不可用时先尝试回退；两者都不可用则暂停并把现有证据交人工/总控，不静默降成轻量模型。

## 专业协调、实施、审查、测试
`model-policy.coordination`：`agent.codex + model.openai.gpt-5-6-terra + high`，回退 `agent.claude-code + model.anthropic.claude-sonnet + high`；适合拆分、集成和交接，不适合取代总控最终决定。

`model-policy.implementation`：`agent.github-copilot-cli + model.openai.gpt-5-3-codex + high`，回退 `agent.codex + model.openai.gpt-5-4 + high`。优先代码任务；模型/宿主不可用时保留未改动状态并交协调者，不自动切到未经策略确认的工具。

`model-policy.review`：`agent.github-copilot-cli + model.anthropic.claude-sonnet + high`，回退 `agent.codex + model.openai.gpt-5-6-terra + high`。审查与安全侧重独立视角和完整证据，输出只读结论。

`model-policy.testing`：`agent.reasonix + model.deepseek.v4-flash + high`，回退 `agent.github-copilot-cli + model.google.gemini-3 + medium`。以快速、可复现执行为主；测试失败需要证据，不因模型降级改变通过标准。

**切换规则：** 仅在宿主不可达、指定模型不可选、上下文不足且压缩会丢失关键契约、或协调者显式要求时切换。切换前在交接中记载原选择、原因、保留上下文和新选择；不得为了节约成本把总控/主审查自动降级。
