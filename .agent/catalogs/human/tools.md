# 工具参考资产目录

本目录记录可被未来智能体蓝图组合的细分 CLI／自动化工具参考。版本、兼容性与项目实际需求应在使用时复核。

## tool.browser-playwright

- **ID：** `tool.browser-playwright`
- **名称：** Playwright
- **GitHub 链接：** <https://github.com/microsoft/playwright>
- **细分任务：** 浏览器自动化、端到端测试、页面交互验证。
- **可继承角色：** 前端实施者、测试工程师、验收工程师。
- **读写能力描述：** 可读取页面与测试结果；脚本可填写表单、点击、下载和改变测试环境中的网页状态。
- **依赖：** Node.js；相应浏览器运行时。
- **许可证：** Apache-2.0。
- **安装方式：** npm 包或项目开发依赖安装。
- **维护/认可度简述：** Microsoft 维护；约 9 万星标，持续发布，是主流跨浏览器测试框架。

## tool.search-ripgrep

- **ID：** `tool.search-ripgrep`
- **名称：** ripgrep
- **GitHub 链接：** <https://github.com/BurntSushi/ripgrep>
- **细分任务：** 受 Git 忽略规则约束的递归文本与正则代码搜索。
- **可继承角色：** 技术调研员、架构师、实施者、代码审查员、测试工程师。
- **读写能力描述：** 仅读取指定目录中的文本并输出匹配位置。
- **依赖：** 本机可执行文件。
- **许可证：** Unlicense。
- **安装方式：** 系统包管理器、预编译发行包或 Cargo 安装。
- **维护/认可度简述：** 约 6 万星标，长期活跃；广泛作为开发与代码分析的基础搜索工具。

## tool.structural-search-ast-grep

- **ID：** `tool.structural-search-ast-grep`
- **名称：** ast-grep
- **GitHub 链接：** <https://github.com/ast-grep/ast-grep>
- **细分任务：** 基于 AST 的结构化代码搜索、规则检查和受规则驱动的重写。
- **可继承角色：** 架构师、实施者、代码审查员。
- **读写能力描述：** 搜索与检查模式仅读；重写模式可修改目标源文件。
- **依赖：** 本机可执行文件；语言解析器随工具提供。
- **许可证：** MIT。
- **安装方式：** npm、Cargo 或预编译发行包。
- **维护/认可度简述：** 约 1.5 万星标，持续维护；适合比纯文本搜索更精确的代码模式分析。

## tool.sast-semgrep

- **ID：** `tool.sast-semgrep`
- **名称：** Semgrep
- **GitHub 链接：** <https://github.com/semgrep/semgrep>
- **细分任务：** 多语言静态代码分析、缺陷模式与安全规则检查。
- **可继承角色：** 代码审查员、安全审查员、质量工程师。
- **读写能力描述：** 扫描模式读取代码、配置与规则并输出发现；修复模式可按规则修改文件。
- **依赖：** Python/pipx、Docker 或官方二进制；项目规则配置。
- **许可证：** LGPL-2.1。
- **安装方式：** pipx、Docker、Homebrew 或官方发行包。
- **维护/认可度简述：** 约 1.6 万星标，持续维护；支持 30 余种语言并可接入编辑器、提交前检查和 CI。

## tool.secret-scan-gitleaks

- **ID：** `tool.secret-scan-gitleaks`
- **名称：** Gitleaks
- **GitHub 链接：** <https://github.com/gitleaks/gitleaks>
- **细分任务：** 工作树与 Git 历史中的密钥、令牌和敏感凭据检测。
- **可继承角色：** 安全审查员、发布工程师、质量工程师。
- **读写能力描述：** 读取工作树和 Git 历史并输出发现；可写入本地报告文件。
- **依赖：** 本机可执行文件；Git 用于历史扫描。
- **许可证：** MIT。
- **安装方式：** Homebrew、Docker、Scoop、Chocolatey 或预编译发行包。
- **维护/认可度简述：** 约 2.8 万星标，持续维护；是常见的开源密钥扫描 CLI。

## tool.sbom-syft

- **ID：** `tool.sbom-syft`
- **名称：** Syft
- **GitHub 链接：** <https://github.com/anchore/syft>
- **细分任务：** 从文件系统、项目目录或容器镜像生成软件物料清单与依赖元数据。
- **可继承角色：** 依赖/许可证顾问、安全审查员、发布工程师。
- **读写能力描述：** 读取目录、归档或镜像元数据并输出 SBOM；可写入报告文件。
- **依赖：** 本机可执行文件；扫描镜像时需要容器运行时或镜像访问能力。
- **许可证：** Apache-2.0。
- **安装方式：** Homebrew、Scoop、Docker 或官方发行包。
- **维护/认可度简述：** 约 9 千星标，Anchore 维护，持续发布；常用于供应链与 SBOM 工作流。

## tool.vulnerability-osv-scanner

- **ID：** `tool.vulnerability-osv-scanner`
- **名称：** OSV-Scanner
- **GitHub 链接：** <https://github.com/google/osv-scanner>
- **细分任务：** 根据 lockfile、SBOM 或源码依赖清单检查已知漏洞。
- **可继承角色：** 安全审查员、依赖/许可证顾问、发布工程师。
- **读写能力描述：** 读取依赖清单、SBOM 或工作树并输出漏洞发现；可查询 OSV 漏洞数据。
- **依赖：** 本机可执行文件；在线漏洞数据访问或离线数据库。
- **许可证：** Apache-2.0。
- **安装方式：** Homebrew、Scoop、Docker、Go 或官方发行包。
- **维护/认可度简述：** 约 1 万星标，Google 维护，持续更新；适合锁文件级依赖风险检查。

## tool.test-vitest

- **ID：** `tool.test-vitest`
- **名称：** Vitest
- **GitHub 链接：** <https://github.com/vitest-dev/vitest>
- **细分任务：** Vite/Node.js 生态的单元测试、集成测试与覆盖率收集。
- **可继承角色：** 前端实施者、Node 后端实施者、测试工程师。
- **读写能力描述：** 读取测试与项目代码并执行测试；可生成覆盖率、快照和报告文件。
- **依赖：** Node.js；通常与 Vite 或项目测试配置配合。
- **许可证：** MIT。
- **安装方式：** npm、pnpm 或 yarn 的项目开发依赖。
- **维护/认可度简述：** 约 1.7 万星标，持续维护；Vite 生态常用的现代测试框架。

## tool.lint-eslint

- **ID：** `tool.lint-eslint`
- **名称：** ESLint
- **GitHub 链接：** <https://github.com/eslint/eslint>
- **细分任务：** JavaScript/TypeScript 的可配置静态检查与自动修复。
- **可继承角色：** 前端实施者、Node 后端实施者、代码审查员、测试工程师。
- **读写能力描述：** 检查模式读取代码和配置；自动修复模式可修改源文件。
- **依赖：** Node.js；项目 ESLint 配置和插件。
- **许可证：** MIT。
- **安装方式：** npm、pnpm 或 yarn 的项目开发依赖。
- **维护/认可度简述：** 约 2.7 万星标，持续维护；JavaScript/TypeScript 生态的主流 lint 工具。

## tool.hooks-pre-commit

- **ID：** `tool.hooks-pre-commit`
- **名称：** pre-commit
- **GitHub 链接：** <https://github.com/pre-commit/pre-commit>
- **细分任务：** 以版本锁定的多语言钩子组合提交前检查。
- **可继承角色：** 实施者、测试工程师、质量工程师、发布工程师。
- **读写能力描述：** 读取 `.pre-commit-config.yaml` 与目标文件；所配置的钩子可检查或修改文件。
- **依赖：** Python/pipx；各钩子的运行时与配置文件。
- **许可证：** MIT。
- **安装方式：** pipx、pip、Homebrew 或项目开发环境安装。
- **维护/认可度简述：** 约 1.5 万星标，持续维护；广泛用于将格式、lint、秘密扫描等检查组合为统一入口。

## tool.workflow-actionlint

- **ID：** `tool.workflow-actionlint`
- **名称：** actionlint
- **GitHub 链接：** <https://github.com/rhysd/actionlint>
- **细分任务：** GitHub Actions 工作流 YAML 的静态校验。
- **可继承角色：** CI 审查员、发布工程师、安全审查员。
- **读写能力描述：** 读取工作流 YAML 与相关配置并输出诊断；不修改工作流文件。
- **依赖：** 本机可执行文件。
- **许可证：** MIT。
- **安装方式：** Homebrew、Scoop、Docker、Go 或官方发行包。
- **维护/认可度简述：** 约 4 千星标，持续维护；专注 GitHub Actions 语义检查，适合作为 CI 配置质量门。

## tool.git-worktree

- **ID：** `tool.git-worktree`
- **名称：** Git CLI（含 worktree）
- **GitHub 链接：** <https://github.com/git/git>
- **细分任务：** 分支、比较、提交、合并及并行工作树生命周期管理。
- **可继承角色：** 总控协调者、专业协调者、实施者、代码审查员、发布工程师。
- **读写能力描述：** 查询命令读取仓库状态、历史与差异；分支、worktree、提交、合并和推送命令可改变本地或远端仓库状态。
- **依赖：** Git 客户端；远端操作时需要网络与仓库凭据。
- **许可证：** GPL-2.0-only。
- **安装方式：** Git for Windows、Homebrew、系统包管理器或官方发行包。
- **维护/认可度简述：** 约 6.2 万星标的官方源码镜像；是分支与工作树策略的基础工具。

## tool.review-aggregator-reviewdog

- **ID：** `tool.review-aggregator-reviewdog`
- **名称：** reviewdog
- **GitHub 链接：** <https://github.com/reviewdog/reviewdog>
- **细分任务：** 统一收集 lint/静态分析输出并呈现为代码审查结果。
- **可继承角色：** 代码审查员、质量工程师、CI 审查员。
- **读写能力描述：** 读取 Git diff 与各分析工具输出；可输出本地报告，接入代码托管平台时可创建审查评论。
- **依赖：** 本机可执行文件；被聚合的分析工具；远端评论时需要平台凭据。
- **许可证：** MIT。
- **安装方式：** Homebrew、Scoop、Go、Docker 或官方发行包。
- **维护/认可度简述：** 约 9 千星标，持续维护；适合将多种质量工具的发现汇总给审查角色。
