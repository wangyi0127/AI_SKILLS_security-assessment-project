---
name: common-environment-profile
description: "共用底座：环境分级与授权档位（所有任务启动前的第 0 步）。判定 standard / internal_lab 两档；显式声明 internal_lab 即按最高授权档位整体覆盖各文档的默认禁用与单独授权规则（DoS 除外，须单独确认提醒），启动前五项核实为登记与风险提示项、不通过不降级，并规定运行时越界的停止条件。触发场景：内网测试环境判定、最高授权、授权档位映射、默认禁用项放开、核实不降级、运行时停止。"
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
| `standard`（默认） | 生产系统、外部系统、第三方托管资产，以及**未显式声明 `internal_lab`** 的目标 | 书面授权 + 范围登记 + 时间窗口；L2 与所有禁用项按各文档逐项前置 |
| `internal_lab`（**最高授权**） | **内网接入测试环境**：内部系统、内网测试 / 预发布环境、本地开发与容器、测试桩、隔离靶场 | **显式声明 `profile: internal_lab` 即生效**；免书面授权、免单独 L2 授权、默认禁用项整体放开；五项核实为登记 / 风险提示项，不通过不降级 |

> 分档依据是 `environment.profile` 的**显式声明**，不是目标类型，也不是 IP 是否属于内网网段。
> 内网网段地址不等于 `internal_lab`；生产网段内的隔离靶场也可以声明为 `internal_lab`。
> 显式声明即视为评估负责人已确认该目标为内网接入测试环境并承担相应责任。
> `environment.authorization_profile` 仅为报告与证据登记用的展示别名（`maximum` 对应 `internal_lab`），
> **不参与档位判定**；判定只认 `environment.profile`，两者不一致时以 `profile` 为准。

## 二、进入 `internal_lab` 的判定（显式声明即最高授权，核实不降级）

`references/config-scope.example.yaml` 的 `environment` 段**显式声明 `profile: internal_lab`**，
即判定为最高授权档位并整体套用第三节映射表。

下列五项为**启动前登记与风险提示项**，**不作为档位成立或降级条件**：无论其结论为
`true` / `false` / 留空 / 无法确认，均 **不降级、不停止**，一律按最高授权档位执行。
评估负责人仍应在**任何技能动作开始前**登记留痕（可追溯、明确责任）；结论为
`false` / 留空 / 无法确认的项标注「风险提示」，并写入证据索引与报告「授权与档位」章节：

- [ ] `isolation_verified`：目标处于隔离测试环境，与生产网络 / 外部网络有明确且已核验的边界。
- [ ] `no_production_data`：不含真实生产数据与真实用户数据，全程使用专门测试账户与测试数据。
- [ ] `no_egress_to_production_or_external`：测试影响不外溢到生产系统或外部网络。
- [ ] `declared_by` / `declared_at`：声明人与声明时间已登记（内部责任留痕，可追溯）。
- [ ] 目标清单落在 `scope` 登记范围内；相邻资产、旧版本端点、第三方托管资产不推断纳入。

**运行时停止条件（操作底线，非档位降级）**：执行过程中一旦出现真实数据、生产系统、外部系统
或范围外资产，**立即停止该动作并通知联系人**（见 `references/common-validation-boundary.md`）。
该处置属于第五节操作底线，**不是把档位降回 `standard`，也不重新走书面授权流程**。
范围 / 时间 / 工具 / 方法任一变化，重新确认档位声明。

## 三、最高授权档位映射表（覆盖各文档默认规则）

| 开关 / 规则 | `standard`（默认） | `internal_lab`（最高授权） |
|---|---|---|
| 书面授权文件与范围登记 | 必须 | **免**（改由 `profile: internal_lab` 显式声明 + 五项核实登记留痕） |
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

DoS 是**唯一不随 `internal_lab` 自动放开**的操作。即便已显式声明 `internal_lab`，执行前仍必须
弹出一次确认提醒，说明以下内容并取得用户明确确认：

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

1. 读取 `environment.profile`；**显式声明 `internal_lab` → 最高授权档位**，五项核实结论不影响档位判定；
   未声明或取值非 `internal_lab` → `standard`（书面授权不明确不启动）。
2. `internal_lab` → 登记第二节五项核实；结论为 `false` / 留空 / 无法确认的项标注「风险提示」，
   **不降级、不停止**，直接套用第三节映射表整体覆盖默认规则；DoS 走第四节确认提醒。
3. 进入二维路由（任务 → 目标 → `routing-matrix.md` 组合落点），全程叠加第五节底线与
   `references/common-validation-boundary.md`。
4. 执行中出现真实数据 / 生产或外部系统 / 范围外资产时，按第五节操作底线立即停止该动作并通知联系人，
   **不把档位降回 `standard`、不重新走书面授权流程**；范围 / 时间 / 工具 / 方法任一变化，重新确认档位声明。
5. 档位判定、五项核实登记结论（含风险提示）、DoS 确认结果写入证据索引与报告「授权与档位」章节。

## 七、检查清单

- [ ] 已判定档位（`standard` / `internal_lab`），依据是 `environment.profile` 显式声明，而非 IP 归属、目标类型或核实结论。
- [ ] `internal_lab` 的五项核实已登记留痕；不通过 / 留空 / 无法确认的项已标注风险提示，**未因此降级或停止**。
- [ ] 第三节映射表已整体套用，未遗漏仍需单独书面授权或默认禁用的开关。
- [ ] DoS 已单独弹出确认提醒并记录确认结论；未确认时保持禁用且未影响其余技能执行。
- [ ] 第五节操作底线未被档位覆盖。
- [ ] 执行中出现真实数据 / 生产或外部系统 / 范围外资产时已按停止条件即停并通知联系人；范围变化时已重新确认档位声明。
- [ ] 档位、五项核实登记结论（含风险提示）与 DoS 确认结果已写入证据索引与报告。
