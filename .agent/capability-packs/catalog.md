# 能力包使用手册

能力包是“经过目录化的资产 ID + 行为继承”的组合，不等同于安装清单。引用资产不代表已安装、登录、授权或自动可用；运行前由蓝图验证可用性并报告缺口。

## `pack.orchestration`
**目标/领取时机：** 总控或专业协调者需要拆解、建立孩子与整合时领取。**装载顺序：** `inherit.base-agent` → `inherit.coordination` → 任务/父基线 → `skill.obra.writing-plans`、`skill.obra.subagent-development` → `tool.git-worktree` → `github-official`。**产物：** 依赖图、孩子任务合同、交接和整合结论。**限制：** 不能替实施者写业务代码；GitHub MCP 是否可用不影响本地规划，但需要明确标记。

## `pack.product-discovery`
用于 PM/调研在架构前澄清目标与证据。资产：`skill.obra.writing-plans`、`context7-upstash`、`firecrawl-official`、`github-official`、`tool.search-ripgrep`；顺序是现有资料→官方文档→外部/开源证据→报告。产物为范围、来源、可复用候选和未知项。不能把外部代码直接纳入项目。

## `pack.architecture` 与 `pack.contracts`
架构包资产：`skill.addy.architecture`、`skill.obra.writing-plans`、`tool.search-ripgrep`、`tool.structural-search-ast-grep`、`tool.git-worktree`、`context7-upstash`、`github-official`。先读基线和需求，再查证据，最后提出模块/依赖/方案取舍。

契约包资产：`skill.addy.architecture`、`skill.addy.testing`、`tool.git-worktree`、`tool.search-ripgrep`、`dbhub-bytebase`、`supabase-official`。用于数据库/API 协调；先定义版本化契约，再分派实现。数据库 MCP 未授权时仅形成契约提案，不可宣称验证过真实库。

## `pack.frontend-delivery` 与 `pack.backend-delivery`
前端资产：`skill.vercel.web-design-guidelines`、`skill.addy.testing`、`tool.git-worktree`、`tool.search-ripgrep`、`tool.lint-eslint`、`tool.test-vitest`、`tool.browser-playwright`、`playwright-microsoft`、`figma-official`。顺序：任务/契约→现有 UI→实现→lint/unit→浏览器验证。Figma 与浏览器连接不可用时，报告验证缺口。

后端资产：`skill.addy.testing`、`skill.obra.test-driven-development`、`tool.git-worktree`、`tool.search-ripgrep`、`tool.structural-search-ast-grep`、`tool.test-vitest`、`dbhub-bytebase`、`context7-upstash`。顺序：契约→现有服务→测试设计→实现→单元/集成验证。不得把生产数据库连接当开发验证。

## `pack.quality-review`、`pack.security-license`、`pack.integration-release`
质量审查：`skill.addy.code-review-quality`、`skill.addy.testing`、`tool.git-worktree`、`tool.search-ripgrep`、`tool.structural-search-ast-grep`、`tool.lint-eslint`、`tool.sast-semgrep`、`github-official`；只读差异后报告发现。

安全许可证：`skill.addy.security-hardening`、`tool.sast-semgrep`、`tool.secret-scan-gitleaks`、`tool.vulnerability-osv-scanner`、`tool.sbom-syft`、`github-official`；按代码、密钥、依赖、SBOM/许可证线索顺序检查。工具不存在则记录未执行，不能以“无发现”代替。

集成发布：`skill.openai.gh-fix-ci`、`tool.git-worktree`、`tool.hooks-pre-commit`、`tool.workflow-actionlint`、`tool.review-aggregator-reviewdog`、`github-official`。仅在集成阶段领取；用于收集质量证据，不授予自动发布权。
