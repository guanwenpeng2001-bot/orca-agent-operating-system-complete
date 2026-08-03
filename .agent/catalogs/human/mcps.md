# MCP 参考资产目录

本文档记录适合未来智能体蓝图按需组合的 MCP 服务参考资产；仅描述公开项目和官方接入方式，不包含任何本地配置或连接信息。

## github-official

- **名称**：GitHub MCP Server
- **GitHub/官方链接**：[github/github-mcp-server](https://github.com/github/github-mcp-server)
- **连接系统**：GitHub 仓库、Issues、Pull requests、Actions、代码质量与安全功能。
- **可解决的细分任务**：读取代码与仓库上下文、检索 Issue/PR、审查 PR、查询 CI、创建 PR。
- **可继承角色**：总控协调者、技术调研员、代码审查员、发布协调者。
- **读写能力描述**：可读取仓库与协作数据；可按启用的工具集创建或修改 GitHub 资源；支持只读模式。
- **授权方式**：GitHub OAuth 或 Personal Access Token。
- **依赖**：Docker 或 Go 二进制；GitHub 账号与相应仓库权限。
- **许可证**：MIT。
- **安装/接入方式**：本地标准输入输出服务或容器；通过工具组、单工具白名单接入 MCP 客户端。
- **维护/认可度简述**：GitHub 官方项目；约 3.2 万 GitHub 星标，近期持续更新。

## playwright-microsoft

- **名称**：Playwright MCP
- **GitHub/官方链接**：[microsoft/playwright-mcp](https://github.com/microsoft/playwright-mcp)
- **连接系统**：Chromium、Firefox、WebKit 浏览器与网页应用。
- **可解决的细分任务**：基于无障碍树的页面定位、端到端测试、表单操作、页面截图、网络模拟与浏览器存储调试。
- **可继承角色**：前端实施者、测试工程师、技术调研员。
- **读写能力描述**：可读取网页状态，也可导航、输入、点击并改变浏览器会话和站点数据。
- **授权方式**：通常不需要服务端令牌；访问受登录保护的站点时使用对应浏览器会话。
- **依赖**：Node.js；Playwright 浏览器，或 Docker 镜像。
- **许可证**：Apache-2.0。
- **安装/接入方式**：通过 npm 包或 Microsoft 容器镜像以本地标准输入输出方式接入。
- **维护/认可度简述**：Microsoft 官方项目；约 3.6 万 GitHub 星标，近期持续更新。

## context7-upstash

- **名称**：Context7
- **GitHub/官方链接**：[upstash/context7](https://github.com/upstash/context7)
- **连接系统**：开源库与框架的版本化官方文档。
- **可解决的细分任务**：查找库标识、获取最新 API 文档、为实现和审查补充版本相关依据。
- **可继承角色**：技术调研员、架构设计师、前后端实施者、代码审查员。
- **读写能力描述**：以检索和读取文档为主，不管理项目代码或第三方系统资源。
- **授权方式**：按其官方服务接入要求使用 API Key 或托管连接。
- **依赖**：MCP 客户端网络访问；可能需要 Context7 API Key。
- **许可证**：MIT。
- **安装/接入方式**：使用其官方 MCP 服务地址或客户端提供的 Context7 集成。
- **维护/认可度简述**：Upstash 维护；约 6 万 GitHub 星标，近期持续更新。

## firecrawl-official

- **名称**：Firecrawl MCP Server
- **GitHub/官方链接**：[firecrawl/firecrawl-mcp-server](https://github.com/firecrawl/firecrawl-mcp-server)
- **连接系统**：公开网页、站内搜索与网页内容提取服务。
- **可解决的细分任务**：技术资料检索、网页抓取、结构化内容提取、竞品与开源项目调研。
- **可继承角色**：产品经理、技术调研员、架构设计师。
- **读写能力描述**：以搜索和读取网页内容为主；可向 Firecrawl 服务提交抓取请求。
- **授权方式**：Firecrawl API Key。
- **依赖**：Node.js 与网络访问；Firecrawl 账户/API 配额。
- **许可证**：MIT。
- **安装/接入方式**：通过官方 npm 服务包或托管 MCP 端点接入。
- **维护/认可度简述**：Firecrawl 官方项目；约 7 千 GitHub 星标，近期持续更新。

## supabase-official

- **名称**：Supabase MCP Server
- **GitHub/官方链接**：[supabase/mcp](https://github.com/supabase/mcp)
- **连接系统**：Supabase 项目、Postgres 数据库、项目配置与开发平台资源。
- **可解决的细分任务**：查看和管理表、查询数据、获取项目配置、辅助数据库与接口契约设计。
- **可继承角色**：数据库/契约协调者、后端实施者、数据库测试工程师。
- **读写能力描述**：可查询项目与数据库；服务能力可包含结构及数据管理操作。
- **授权方式**：Supabase OAuth 或项目级访问凭据。
- **依赖**：Supabase 项目、网络访问与 MCP 客户端。
- **许可证**：Apache-2.0。
- **安装/接入方式**：通过 Supabase Dashboard 生成项目 MCP 连接，或使用官方服务包接入。
- **维护/认可度简述**：Supabase 官方项目；约 2.8 千 GitHub 星标，近期持续更新。

## dbhub-bytebase

- **名称**：DBHub
- **GitHub/官方链接**：[bytebase/dbhub](https://github.com/bytebase/dbhub)
- **连接系统**：PostgreSQL、MySQL、SQL Server、MariaDB 与 SQLite。
- **可解决的细分任务**：数据库模式浏览、SQL 查询、跨数据库开发与验证。
- **可继承角色**：数据库/契约协调者、后端实施者、后端审查员、测试工程师。
- **读写能力描述**：可连接数据库并执行其支持的数据库操作；具体读写范围取决于连接账户权限。
- **授权方式**：数据库连接字符串或数据库账户凭据。
- **依赖**：目标数据库可访问性与对应驱动/网络条件。
- **许可证**：MIT。
- **安装/接入方式**：以 DBHub MCP 服务进程接入，并提供目标数据库连接配置。
- **维护/认可度简述**：Bytebase 维护；约 3.3 千 GitHub 星标，近期持续更新。

## filesystem-reference

- **名称**：Filesystem MCP Server
- **GitHub/官方链接**：[modelcontextprotocol/servers — filesystem](https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem)
- **连接系统**：本地或容器挂载的文件系统目录。
- **可解决的细分任务**：读取、搜索、编辑文件，目录枚举与工作树文件上下文获取。
- **可继承角色**：实施者、测试工程师、代码审查员、协调者。
- **读写能力描述**：支持读取、写入、创建、移动与删除指定目录中的文件；可由 Roots 或启动参数限定目录。
- **授权方式**：本机进程权限与允许目录/Roots 授权。
- **依赖**：Node.js 或 Docker；MCP 客户端需支持 Roots 或提供允许目录。
- **许可证**：上游参考仓库在 GitHub API 中标记为 NOASSERTION。
- **安装/接入方式**：使用 npm 包 `@modelcontextprotocol/server-filesystem` 或容器方式接入，并传入允许目录。
- **维护/认可度简述**：MCP 官方参考实现；上游仓库约 8.9 万 GitHub 星标，近期持续更新。

## figma-official

- **名称**：Figma MCP Server
- **GitHub/官方链接**：[Figma MCP 官方指南](https://github.com/figma/mcp-server-guide)
- **连接系统**：Figma 文件、设计节点、组件、变量与 Code Connect。
- **可解决的细分任务**：提取设计上下文、从选定设计生成代码、读取设计系统信息、更新画布内容。
- **可继承角色**：前端协调者、UI 实施者、设计审查员。
- **读写能力描述**：可读取 Figma 设计上下文；远程服务支持创建和修改画布内容。
- **授权方式**：Figma OAuth/账号会话与文件访问权限。
- **依赖**：支持 Streamable HTTP 的 MCP 客户端；Figma 席位和文件访问权限。
- **许可证**：服务受 Figma Developer Terms 约束；指南仓库未声明 SPDX 许可证。
- **安装/接入方式**：接入 Figma 官方远程 MCP 端点；可使用官方插件/指南配置。
- **维护/认可度简述**：Figma 官方远程服务；指南仓库约 1.8 千 GitHub 星标，近期持续更新。

## atlassian-official

- **名称**：Atlassian MCP Server
- **GitHub/官方链接**：[atlassian/atlassian-mcp-server](https://github.com/atlassian/atlassian-mcp-server)
- **连接系统**：Jira、Confluence、Jira Service Management、Bitbucket 与 Compass。
- **可解决的细分任务**：读取需求与知识库、检索工单、同步项目状态、辅助任务分解与交接。
- **可继承角色**：产品经理、总控协调者、技术调研员。
- **读写能力描述**：可读取协作与知识内容；支持的系统资源可由授权范围允许创建或更新。
- **授权方式**：OAuth 2.1 或 Atlassian API Token。
- **依赖**：Atlassian Cloud 账户、组织资源访问权限与网络访问。
- **许可证**：Apache-2.0。
- **安装/接入方式**：接入 Atlassian 官方远程 MCP 服务，使用 OAuth 或 API Token 认证。
- **维护/认可度简述**：Atlassian 官方项目；约 900 GitHub 星标，近期持续更新。

## sentry-official

- **名称**：Sentry MCP
- **GitHub/官方链接**：[getsentry/sentry-mcp](https://github.com/getsentry/sentry-mcp)
- **连接系统**：Sentry 错误、事件、性能与问题追踪数据。
- **可解决的细分任务**：定位线上异常、关联版本与堆栈、辅助故障分析和回归验证。
- **可继承角色**：测试工程师、故障分析员、后端协调者。
- **读写能力描述**：主要读取 Sentry 观测数据；可用操作范围由 Sentry 访问令牌和组织权限决定。
- **授权方式**：Sentry OAuth 或访问令牌。
- **依赖**：Sentry 组织/项目与网络访问。
- **许可证**：仓库未声明 SPDX 许可证。
- **安装/接入方式**：按照 Sentry 官方 MCP 服务文档接入客户端并完成 Sentry 授权。
- **维护/认可度简述**：Sentry 官方项目；约 800 GitHub 星标，近期持续更新。

## notion-official

- **名称**：Notion MCP Server
- **GitHub/官方链接**：[makenotion/notion-mcp-server](https://github.com/makenotion/notion-mcp-server)
- **连接系统**：Notion 页面、数据源、数据库与评论内容。
- **可解决的细分任务**：检索项目文档、读取规范、维护任务资料、创建或编辑页面。
- **可继承角色**：产品经理、技术调研员、总控协调者。
- **读写能力描述**：可读取与编辑被授权的 Notion 页面和数据源。
- **授权方式**：Notion OAuth 或内部集成 Token，并按页面/数据源授权。
- **依赖**：Notion 工作区、集成授权与网络访问。
- **许可证**：MIT。
- **安装/接入方式**：优先接入 Notion 官方远程 OAuth MCP；本地 npm 服务包仍可用于兼容场景。
- **维护/认可度简述**：Notion 官方项目；约 4.6 千 GitHub 星标。官方说明优先维护远程 OAuth MCP，本地仓库可能在未来停止支持。

## google-cloud-official

- **名称**：Google MCP
- **GitHub/官方链接**：[google/mcp](https://github.com/google/mcp)
- **连接系统**：Google Cloud、Google Workspace、Cloud SQL、BigQuery、GKE 等服务。
- **可解决的细分任务**：读取云资源与开发文档、数据库和基础设施协作、Google Workspace 项目资料整合。
- **可继承角色**：架构设计师、数据库/契约协调者、云基础设施实施者、技术调研员。
- **读写能力描述**：服务能力随所选 Google MCP 和 Cloud IAM 权限变化，可包含读取、部署与资源管理。
- **授权方式**：Google OAuth、服务账号或 Google Cloud IAM。
- **依赖**：Google Cloud/Workspace 账户、对应产品启用状态和网络访问。
- **许可证**：Apache-2.0。
- **安装/接入方式**：按 Google 官方目录选择受管远程 MCP 或开源服务器/扩展进行接入。
- **维护/认可度简述**：Google 官方目录项目；约 4.5 千 GitHub 星标，近期持续更新。
