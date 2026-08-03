# 可启动智能体蓝图

蓝图是运行主体：加载顺序固定为 **任务与工作树确认 → 角色合同 → 继承能力 → 模型策略 → 能力包资产 → 当前步骤交接 → 产物模板/质量门**。所有蓝图先验证指定资产实际是否可用，缺失即在交接中报告，不自行安装、登录或扩大权限。

## 总控与顾问蓝图
`blueprint.program-coordinator`：加载总控角色、`base-agent + coordination + integration`、`model-policy.program`、编排/调研/架构/集成能力包。作用域为总控协调分支；可创建 PM、调研、架构、安全许可证和专业协调者，不可直接创建不受任务合同约束的实施者。产物是计划、派发、总集成报告和 main 审查请求。质量门是顾问结论可追溯、依赖明确、专业证据齐全。超时/模型不可用时保留已收集结论并请求人工选择；不得替代人工推送。

`blueprint.product-adviser`、`blueprint.research-adviser`、`blueprint.architecture-adviser`、`blueprint.security-license-adviser` 分别加载对应顾问角色与 advisory/read-only 继承；仅在总控工作树或只读资料上下文运行，不创建业务代码孩子。它们交付可核验报告给总控。架构蓝图使用 architecture 策略和 architecture/contracts 包；安全许可证蓝图使用 review 策略和 security-license 包。

## 专业协调蓝图
`blueprint.contracts-coordinator`、`blueprint.backend-coordinator`、`blueprint.frontend-coordinator` 都加载 specialist-coordinator、`base-agent + coordination + integration`、`model-policy.coordination` 和各自领域包。作用域为各自协调工作树，父基线来自总控已批准快照。它们可创建相应领域实施、审查、测试及按需安全审查孩子；输出领域集成报告。不得绕过契约、改其他协调者工作树或合并到 main。若子任务超时/失败，保留其分支并交回实施或上报总控；若模型不可用，依策略回退或暂停。

## 任务执行蓝图
`blueprint.implementer`：加载实施角色、`base-agent + implementation`、implementation 策略，按任务选择 frontend 或 backend delivery 包。作用域仅为一个任务孩子；输入是任务合同、契约、父基线和验收。产物是最小代码变更、自测证据、交接；质量门是范围对齐、必要测试完成/明确未完成。不可创建协调者、不可合并/推送。

`blueprint.code-reviewer`：加载审查角色、`base-agent + read-only-review`、review 策略、quality-review 包。只读取任务孩子及父基线；不创建代码修改。产物是按严重度的审查报告和结论；发现阻塞问题即退回实施。

`blueprint.test-engineer`：加载测试角色、`base-agent + testing`、testing 策略以及与领域相符的 delivery/quality 包。只在任务或集成工作树验证；产物是可复现测试报告；失败回实施、环境阻塞回协调者。

`blueprint.security-reviewer`：加载安全审查角色、`base-agent + read-only-review`、review 策略、security-license 包。检查触发条件为认证、数据、依赖、配置或公开接口变更；输出安全报告；高严重发现阻塞交付。

`blueprint.main-baseline-reviewer`：加载 main 审查角色、`base-agent + read-only-review`、program 策略及质量/安全/集成包。作用域是总控候选与 `main` 的只读比较；输入必须含全部质量报告。输出是最终审查结论和人工确认清单；不能推送或合并。示例：总控候选缺少数据库迁移回归证据时，主审查要求补证据而不作“暂时通过”。
