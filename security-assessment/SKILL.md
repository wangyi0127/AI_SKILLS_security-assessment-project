---
name: security-assessment
display_name: 信息系统安全评估
display_name_en: Information System Security Assessment
description: "用于经授权或内网接入测试环境最高授权档位下的信息系统安全评估，支持漏洞扫描、漏洞测试、渗透测试、代码审计和基线核查，覆盖域名/IP、WEB、API、APP、AI应用、小程序与云租户；第 0 步先判定环境授权档位。"
description_zh: "面向信息系统的安全评估技能：漏洞扫描、漏洞测试、渗透测试、代码审计、基线核查五大任务，覆盖域名/IP、WEB、API、移动APP、AI应用、小程序、云租户七类目标；第 0 步判定 standard / internal_lab 授权档位，内网测试环境命中最高授权时整体放开默认禁用项（DoS 须确认），再走二维路由与 L0-L2 分级执行，产出可溯源报告。"
description_en: "Information system security assessment skill: five tasks (vulnerability scanning, vulnerability testing, penetration testing, code audit, baseline review) across seven target types (domain/IP, WEB, API, mobile app, AI app, mini-program, cloud tenant). Step 0 resolves the authorization profile (standard / internal_lab); an internal lab target uses the maximum profile with default-denied operations unlocked (DoS still needs confirmation), followed by 2D routing, L0-L2 execution and traceable reports."
examples_zh:
  - "按 security-assessment 技能，对以下授权域名做一次漏洞扫描。"
  - "用漏洞测试流程，对这个 WEB API 按目标信号选测漏洞类型。"
  - "对这份授权源码做代码审计，只出文件:行级候选清单。"
  - "这是内网接入测试环境，按最高授权档位对以下目标做一次渗透测试。"
examples_en:
  - "Use the security-assessment skill to scan these authorized domains."
  - "Apply the vulnerability testing workflow to this WEB API."
  - "Audit this authorized source code and return file-line findings."
  - "This is an internal lab target; run a penetration test at the maximum authorization profile."
version: 1.1.0
author: wangyi0127
---

# 信息系统安全评估

## 第 0 步（先于路由）：判定环境授权档位

加载 `references/common-environment-profile.md`，按 `references/config-scope.example.yaml` 的
`environment.profile` 判定档位，再决定是否按最高授权执行：

- **显式声明 `profile: internal_lab`（内网接入测试环境）** → **最高授权档位**：
  免书面授权、免单独 L2 授权、
  各文档「默认禁用 / 须单独授权」项整体放开，**按最高授权执行全部技能**；
  三项环境属性（隔离边界 / 不含真实数据 / 不外溢生产或外部）、声明人 / 时间与范围登记
  合计五项为**登记 / 风险提示项**，不通过 / 留空 / 无法确认只标注提示，**不降级、不停止**；
  **DoS 除外**，须单独弹出确认提醒并取得明确确认后方可执行。
- **未显式声明 `internal_lab`** → `standard` 档位：书面授权不明确不启动，L2 与禁用项按各文档逐项前置。
- **运行时出现真实数据 / 生产或外部系统 / 范围外资产** → 按操作底线立即停止该动作并通知联系人，
  **不把档位降回 `standard`、不重新走书面授权流程**。

档位判定完成后，使用方式：**先给任务类型，再给目标类型**，本入口据此二维路由；
二者任一不明确时先停止并确认。本文件中的资源路径均相对于技能根目录；参考资料统一从
`references/` 加载。

**文件命名约定**：`common-*.md`（共用底座）、`tasks-*.md`（任务流程）、`targets-*.md`（目标适配）、
`techniques-*.md`（漏洞技术库）；frontmatter 的 `name` 采用单数前缀（`common-*` / `task-*` /
`target-*` / `technique-*`）。文档内不带路径的裸文件名均指 `references/` 下的同名文件；
`techniques-README.md` 信号映射表中的技术 ID 不带 `.md`，对应 `references/techniques-<ID>.md`；
`SKILL.md` 指技能根目录的入口文件，不在 `references/` 下。

> **优先级声明**：`common-environment-profile.md` 第三节的档位映射表优先级高于本文件及
> `tasks-*.md`、`targets-*.md`、`techniques-*.md`、`routing-matrix.md` 中描述的
> `standard` 默认禁用规则。那些表述保持不变，仅描述 `standard` 档位。

## 二维路由

### 第一步：确定任务类型 → 加载流程（references/tasks-*.md）

| 用户任务类型 | 加载流程 | 强度与产出 |
|---|---|---|
| 漏洞扫描 | `references/tasks-vulnerability-scanning.md` | 广度优先、L0/L1、候选发现清单（待核实） |
| 漏洞测试 | `references/tasks-vulnerability-testing.md` | 按漏洞类型选测、L1 为主、逐类测试清单 |
| 渗透测试 | `references/tasks-penetration-testing.md` | 六阶段全链路、可含 L2、攻击链报告 |
| 代码审计 | `references/tasks-code-audit.md` | 仅 L0 静态、文件:行级候选缺陷清单（待核实） |
| 基线核查 | `references/tasks-baseline-review.md` | L0/L1 只读、基线偏差清单（初判） |

### 第二步：确定目标类型 → 加载适配（references/targets-*.md）

| 用户目标类型 | 加载适配 |
|---|---|
| 域名 / IP / IP 段 | `references/targets-domain-ip.md` |
| WEB 系统 | `references/targets-web.md` |
| WEB API | `references/targets-api.md` |
| 移动 APP | `references/targets-mobile.md`（后端接口转 API） |
| AI 应用 / 大模型服务 | `references/targets-ai-app.md` |
| 微信小程序 | `references/targets-mini-program.md`（后端接口转 API） |
| 云租户 / IAM | `references/targets-cloud.md`（全程只读） |

**组合落点**：任务类型与目标类型交叉后的加载文档、强度上限与产出重点，见 `references/routing-matrix.md`。
命中 `internal_lab` 档位时，该矩阵的强度上限表由档位映射表覆盖，按需可升至 L2。

### 第三步：按需调用能力

- **共用底座**（`references/common-*.md`，所有任务必经）：环境档位、授权范围、资产与攻击面侦察、
  证据与定级、验证边界、报告与质量校验、整改跟踪；威胁建模为可选分析。
- **漏洞技术库**（`references/techniques-*.md`，按任务信号选择，30 类 / 16 个文档）：前端与目录 / URL 资源探测、
  XSS、组件供应链、访问认证、业务逻辑、注入接口、密码学缺陷、日志监控、信息泄露、客户端、DoS（默认禁用）、
  弱口令与默认凭据（凭据验证默认禁用）、未授权访问与匿名可达（只读判定）；
  AI/LLM 类：提示词注入、Agent 与模型供应链、数据隐私与隔离（模型资源滥用默认禁用）。
  索引见 `references/techniques-README.md`。
  > 括号内「默认禁用」描述 `standard` 档位；`internal_lab` 档位下按映射表全量启用（DoS 须确认）。

## 共用底座（references/common-*.md）

- [ ] `common-environment-profile.md` — 环境分级与授权档位（第 0 步；最高授权档位覆盖规则、DoS 确认）。
- [ ] `common-authorization.md` — 授权、范围校验、L0/L1/L2 分级、停止条件。
- [ ] `common-asset-recon.md` — 资产清单、L0/L1 侦察、攻击面清单。
- [ ] `common-evidence-rating.md` — 证据规范、严重性定级（初判）。
- [ ] `common-validation-boundary.md` — 禁止自动利用、L2 单独授权、证明即止、脱敏。
- [ ] `common-reporting.md` — 报告编写、攻击链还原、三层修复、质量校验。
- [ ] `common-remediation.md` — 整改跟踪、复测授权、复盘。
- `common-threat-modeling.md` — 可选分析，全程被动。

## 数据契约

- 下游只能引用上游状态为「已确认」或「已核实」的数据；「推测」「未经核实」仅作线索，
  不写入报告结论；扫描器原始输出不直接作为结论。
- 资产标识、发现编号、证据编号三方一致可回溯。
- 所有产出标「待核实」、定级标「初判」，经资产所有者确认后流转。
- `internal_lab` 档位另须登记：档位判定、五项核实结论（含风险提示）、声明人 / 时间、DoS 确认结论。

## 停止条件

无法核实范围、出现意外服务影响、暴露敏感数据或收到使用未批准技术的要求时，停止并通知指定联系人。
范围、时间、工具、方法任一变化，重新确认授权与档位声明；运行时出现真实数据 / 生产或外部系统 / 范围外资产时按操作底线即停并通知联系人（不降级）。

## 安全红线（所有层级通用）

- **档位决定授权基线**：`standard` 档位授权优先，书面授权不明确不启动；`internal_lab` 档位
  （内网接入测试环境，显式声明 `profile: internal_lab`）按最高授权执行，免书面授权与单独 L2 授权；
  五项核实不通过 / 留空 / 无法确认**不降级、不停止**。
  执行中出现真实数据 / 生产或外部系统 / 范围外资产时，按操作底线立即停止该动作并通知联系人。
- **最高授权档位放开范围**：L0/L1/L2 全强度、各任务强度上限、侵入式验证、L2 受控验证、
  凭据验证、模型资源滥用、未授权访问探测启用、复测、技术库全量启用与单独授权引用等，
  按 `references/common-environment-profile.md` 第三节映射表整体覆盖，不再逐项索要授权。
- **DoS 例外**：即便 `internal_lab` 仍保持默认禁用，须单独弹出确认提醒并取得明确确认后执行；
  未确认或拒绝不影响其余技能按最高档位运行。
- **档位不覆盖的操作底线**（任何档位均适用，见档位文档第五节）：不落地针对目标的执行命令、
  利用代码或武器化载荷；不获取 / 运行漏洞利用代码；不提供弱口令字典、爆破工具命令、
  目录爆破字典或针对目标的执行步骤；L2 保留隔离 / 人工执行 / 证明即止 / 回滚；
  凭据验证仅测试账户、极小次数、限速、不触发锁定；未授权访问仅只读认证要求判定，
  不读取数据、不写入、不执行服务命令、不利用可达性。
- 全部使用专门测试账户，不触碰真实用户数据；证据与报告脱敏，仅向授权接收者分享。
- 不向授权体系外的第三方模型或服务发送目标敏感数据；AI 类验证仅用测试账户与无害标记。

各流程、目标与技术文档的详细检查清单见对应文件；其中「默认禁用 / 须单独授权」表述描述
`standard` 档位，命中 `internal_lab` 时以档位映射表为准。
