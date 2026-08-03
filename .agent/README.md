# 智能体驱动研发体系

`.agent/` 是本仓库的智能体研发操作系统：它把资产目录、角色边界、能力继承、能力包、模型策略、智能体蓝图、工作流、Git 规则、模板与验收资料放在同一处。它帮助团队把复杂研发任务组织成可审查的交接链，而不是把智能体当成无边界的自动化脚本。

本目录不会自动安装 Skill、连接 MCP、调用模型、创建工作树、合并分支或推送 GitHub。外部能力能否使用，必须在实际本地或云端宿主中重新核验；目录中也不保存令牌、密钥和账号信息。

## 从这里开始

1. 先读 [体系说明书](docs/system-handbook.md)，理解任务、角色、蓝图、工作流、分支、工作树和环境的关系。
2. 读 [资产治理与选择指南](docs/asset-governance-and-selection.md)，再选择 Skill、MCP、Tool、智能体与模型。
3. 用 [任务入口模板](templates/task-intake.md) 记录真实需求。
4. 按 [智能体日常运行手册](runbooks/agent-operations.md) 启动总控、专业协调者和任务孩子。
5. 涉及本地、Codespaces、远程 Orca 或 GitHub 时，遵循 [环境协作运行手册](runbooks/environment-collaboration.md)。
6. 用 [完整交付演练](examples/complete-delivery-walkthrough.md) 和 [验收导航](docs/delivery-and-acceptance-guide.md) 核验全链路。

## 运行主链

`任务入口 → 总控蓝图 → 顾问结论 → 契约优先 → 专业协调者 → 任务孩子（实施/审查/测试/按需安全）→ 专业整合 → 总控集成 → main 审查 → 人工确认 → GitHub`。

总控从 `main` 基线开始，专业协调者从总控确认后的基线开始，任务孩子从专业协调者当前基线开始。每一层失败都回到最近的责任层修复，任何智能体都不替代最终人工确认。

## 内容导航

| 内容 | 人类阅读入口 | 机器索引/配置 |
|---|---|---|
| 基础能力资产 | `catalogs/human/` | `catalogs/machine/` |
| 按领域选择的机器资产 | `docs/asset-governance-and-selection.md` | `catalogs/{skills,mcps,tools,agents,models}/` |
| 角色合同 | `roles/catalog.md` | `roles/catalog.yml` |
| 能力继承 | `capability-inheritance/catalog.md` | `capability-inheritance/catalog.yml` |
| 能力包 | `capability-packs/catalog.md` | `capability-packs/catalog.yml` |
| 模型策略 | `model-policies/catalog.md` | `model-policies/catalog.yml` |
| 可启动蓝图 | `agents/blueprints.md` | `agents/blueprints.yml` |
| 行动工作流 | `workflows/catalog.md` | `workflows/catalog.yml` |
| 分支/质量/交接规则 | `policies/governance.md` | `policies/governance.yml` |
| 报告与交接模板 | `templates/README.md` | `templates/index.yml` |
| 端到端验证 | `validation/feature-delivery-simulation.md` | 本清单及运行手册 |

## 当前事实与边界

资产目录整理了可供未来组合的来源与说明；它们是参考资产而非已部署承诺。模型和智能体的真实可用性会受订阅、安装、网络、账户和宿主环境影响。工作流指导行为，但不能跳过项目测试、Git 审查或人工确认。详情请见体系说明书与资产治理指南。
