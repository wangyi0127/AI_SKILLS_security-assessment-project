---
name: common-environment-profile
description: 共用底座：环境分级与授权档位（所有任务启动前的第 0 步）。判定 standard / internal_lab 两档；命中「内网接入测试环境」时按最高授权档位整体覆盖各文档的默认禁用与单独授权规则（DoS 除外，须单独确认提醒），并规定启动前环境属性核实、运行时降级与退出机制。触发场景：内网测试环境判定、最高授权、授权档位映射、默认禁用项放开、环境属性核实、档位降级。
---

# 环境分级与授权档位（共用底座 · 第 0 步）

本文件是**授权档位的唯一判定入口**，位于二维路由（任务 → 目标）之前，所有任务类型必经。

**优先级声明**：`tasks-*.md`、`targets-*.md`、`techniques-*.md`、`routing-matrix.md`、
`common-*.md`、`templates/*.md` 与 `config-scope.example.yaml` 中出现的「默认禁用 /
须单独书面授权 / 强度上限 / 须提供授权引用」等表述，描述的是 **`standard` 档位**下的默认规则。
当且仅当判定为 **`internal_lab` 最高授权档位**时，按本文件第三节的映射表**整体覆盖**这些默认规则，
不再逐项向用户索要授权。各文档原有表述保持不变，用于 `standard` 档位。

## 一、档位定义

| 档位 | 适用场景 | 授权基线 |
|---|---|---|
| `standard`（默认） | 生产系统、外部系统、第三方托管资产，以及**未声明或无法核实环境属性**的目标 | 书面授权 + 范围登记 + 时间窗口；L2 与所有禁用项按各文档逐项前置 |
| `internal_lab`（**最高授权**） | **内网接入测试环境**：内部系统、内网测试 / 预发布环境、本地开发与容器、测试桩、隔离靶场 | 显式声明 + 启动前环境属性核实通过；免书面授权、免单独 L2 授权、默认禁用项整体放开 |

> 分档依据是**环境属性**，不是目标类型，也不是 IP 是否属于内网网段。
> 内网网段地址不等于 `internal_lab`；生产网段内的隔离靶场也可以是 `internal_lab`（须核实隔离边界）。
> `environment.authorization_profile` 仅为报告与证据登记用的展示别名（`maximum` 对应 `internal_lab`），
> **不参与档位判定**；判定只认 `environment.profile`，两者不一致时以 `profile` 为准。

## 二、进入 `internal_lab` 的前置（启动前逐条核实，缺一即降级）

`references/config-scope.example.yaml` 的 `environment` 段须显式声明 `profile: internal_lab`，
并由评估负责人在**任何技能动作开始前**核实以下**三项环境属性 + 两项登记条件（合计五项）**；任一为 false、留空或无法确认 →
自动降级为 `standard`，停止并回到书面授权流程：

- [ ] `isolation_verified`：目标处于隔离测试环境，与生产网络 / 外部网络有明确且已核验的边界。
- [ ] `no_production_data`：不含真实生产数据与真实用户数据，全程使用专门测试账户与测试数据。
- [ ] `no_egress_to_production_or_external`：测试影响不外溢到生产系统或外部网络。
- [ ] `declared_by` / `declared_at`：声明人与声明时间已登记（内部责任留痕，可追溯）。
- [ ] 目标清单落在 `scope` 登记范围内；相邻资产、旧版本端点、第三方托管资产不推断纳入。

**运行时退出**：执行过程中一旦出现真实数据、生产系统、外部系统或范围外资产，或环境属性发生变化，
立即退出 `internal_lab`，按 `standard` 档位停止并通知联系人，重新走书面授权
（见 `references/common-authorization.md` 停止条件）。范围 / 时间 / 工具 / 方法任一变化，重新确认档位。

## 三、最高授权档位映射表（覆盖各文档默认规则）

| 开关 / 规则 | `standard`（默认） | `internal_lab`（最高授权） |
|---|---|---|
| 书面授权文件与范围登记 | 必须 | **免**（改由环境声明 + 三项核实 + 声明人留痕） |
| 授权时间窗口 | 必须登记 | 由档位声明覆盖，仍记录起止时间便于追溯 |
| L2 单独书面授权 / `task_profile.penetration_testing.l2_validation_authorization` | 必须逐项、须非空 | **免**；隔离 / 人工执行 / 证明即止 / 回滚说明四项仍保留 |
| `task_profile.penetration_testing.authorization_level` | `L0` | **`L2`** |
| 任务强度上限（扫描 L1 / 漏洞测试 L1 / 代码审计 L0 / 基线 L0–L1 / 云租户 L1） | 不可越级 | **放开**：任何任务按需可升至 L2 受控验证，不受 `routing-matrix.md` 上限表约束 |
| `limits.mode` | `documentation-only` | **`active`** |
| `limits.intrusive_validation` | `false` | **`true`** |
| `task_profile.*.enabled` | 仅开启本次所选任务 | 所选任务及其配套能力**全量开启** |
| `technique_selection.enabled_techniques` | 按信号逐类选择并登记依据 | **全量启用**（30 类 / 16 个技术文档），选择依据登记为「`internal_lab` 最高授权档位」 |
| `technique_selection.credential_testing.allowed` | `false`（四项前置） | **`true`**，四项前置中的授权类条件由档位声明满足；测试账户、限速、证明即止、脱敏仍须满足 |
| `technique_selection.credential_testing.max_attempts_per_account` | `0`（禁用） | 由档位声明限定极小次数，仅测试账户、限速、人工、不触发锁定 |
| 模型资源滥用（`techniques-llm-data-privacy.md`） | 默认禁用，比照 DoS 三项前置 | **放开**，遵守限速与 token 上限，仅测试数据与无害标记 |
| `technique_selection.unauth_access_probing.enabled` | 随信号启用 | **`true`**（仍为只读判定，不读数据 / 不写入 / 不执行服务命令） |
| `targets.test_accounts_provided` | 须所有者提供 | **`true`**（专门测试账户与测试数据） |
| `common.retest_authorization_reference` | 须非空方可复测 | 可留空，复测按档位执行（`common-remediation.md` 同步） |
| `analysis.threat_modeling` | 可选 | 默认纳入 |
| `tools-README.md` 的书面授权前置、`common-threat-modeling.md` 的授权范围前置 | 必须 | 由档位声明覆盖 |
| `targets-*.md` / `techniques-*.md` 中「L2 须单独授权」「验证默认禁用」 | 逐项前置 | 统一由档位覆盖；仅 DoS 例外 |
| **`technique_selection.dos_testing.allowed`** | `false` | **保持 `false`，须单独确认提醒后方可置 `true`**（见第四节） |

> 档位放开的是**授权状态与流程动作**，不改变技能库的文档形态约束：仍不落地针对目标的执行命令、
> 利用代码、武器化载荷，不提供弱口令字典、爆破工具命令或目录爆破字典（见第五节）。

## 四、DoS 确认提醒（唯一保留的确认项）

DoS 是**唯一不随 `internal_lab` 自动放开**的操作。即便档位核实通过，执行前仍必须弹出一次
确认提醒，说明以下内容并取得用户明确确认：

- 目标虽为内网测试环境，但 DoS 可能造成靶场自身不可用、影响同网段其他测试系统或共享资源；
- 仅允许低强度、单源、非高峰时段、人工执行、证明即止；
- 禁止分布式 / 多源压测、第三方托管 / CDN 目标、可能造成数据破坏或持久影响的操作；
- 出现任何服务异常立即停止并通知联系人。

用户明确确认后，才把 `technique_selection.dos_testing.allowed` 置 `true`，并登记确认人、确认时间与确认结论；
未确认或拒绝则保持禁用，**其余技能照常按最高档位执行**，不因 DoS 未确认而整体降级。
确认结果写入证据索引（见 `references/evidence-README.md`）与报告「授权与档位」章节。
详细核查点与硬红线见 `references/techniques-dos.md`。

## 五、档位不覆盖的操作底线（任何档位均适用）

以下属于方法学与证据规范，不是「需授权才可执行的开关」，**不因档位放开**：

- 不落地针对目标的执行命令、利用代码或武器化载荷；不获取 / 运行漏洞利用代码；
  不提供弱口令字典、爆破工具命令、目录爆破字典或针对目标的执行步骤。
- 全部使用专门测试账户与测试数据，不触碰真实用户数据；证据与报告脱敏，仅向授权接收者分享。
- 不向授权体系外的第三方模型或服务发送目标敏感数据；AI 类验证仅用测试账户与无害标记。
- 出现未授权服务、意外服务影响、敏感数据暴露时立即按 `references/common-validation-boundary.md` 停止。
- 所有产出标「待核实」、定级标「初判」，经资产所有者确认后按数据契约流转；扫描器原始输出不直接作为结论。
- 资产标识、发现编号、证据编号三方一致可回溯。

## 六、决策顺序（AI 执行）

1. 读取 `environment.profile`；未声明、取值非 `internal_lab` 或环境属性无法核实 → `standard`。
2. `internal_lab` → 逐条核实第二节三项环境属性与两项登记条件（合计五项）；任一不通过 → **降级 `standard` 并停止**，索要书面授权。
3. 核实通过 → 套用第三节映射表整体覆盖默认规则；DoS 走第四节确认提醒。
4. 进入二维路由（任务 → 目标 → `routing-matrix.md` 组合落点），全程叠加第五节底线与
   `references/common-validation-boundary.md`。
5. 档位判定、环境核实结论、DoS 确认结果写入证据索引与报告「授权与档位」章节。

## 七、检查清单

- [ ] 已判定档位（`standard` / `internal_lab`），依据是环境属性而非 IP 归属或目标类型。
- [ ] `internal_lab` 的三项环境属性、声明人 / 声明时间与范围登记（合计五项）已逐条核实并登记，可追溯。
- [ ] 第三节映射表已整体套用，未遗漏仍需单独书面授权或默认禁用的开关。
- [ ] DoS 已单独弹出确认提醒并记录确认结论；未确认时保持禁用且未影响其余技能执行。
- [ ] 第五节操作底线未被档位覆盖。
- [ ] 执行中未出现真实数据 / 生产或外部系统 / 范围外资产；范围变化时已重新确认档位。
- [ ] 档位、核实结论与 DoS 确认结果已写入证据索引与报告。
