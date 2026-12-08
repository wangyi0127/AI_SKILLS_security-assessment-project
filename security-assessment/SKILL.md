---
name: security-assessment
display_name: 信息系统安全评估
display_name_en: Information System Security Assessment
description: "用于经授权或内部测试环境豁免下的信息系统安全评估，支持漏洞扫描、漏洞测试、渗透测试、代码审计和基线核查，覆盖域名/IP、WEB、API、APP、AI应用、小程序与云租户。"
description_zh: "面向信息系统的安全评估技能：漏洞扫描、漏洞测试、渗透测试、代码审计、基线核查五大任务，覆盖域名/IP、WEB、API、移动APP、AI应用、小程序、云租户七类目标，二维路由、L0-L2 分级执行，产出可溯源报告。"
description_en: "Information system security assessment skill: five tasks (vulnerability scanning, vulnerability testing, penetration testing, code audit, baseline review) across seven target types (domain/IP, WEB, API, mobile app, AI app, mini-program, cloud tenant), with 2D routing, L0-L2 execution and traceable reports."
examples_zh:
  - "按 security-assessment 技能，对以下授权域名做一次漏洞扫描。"
  - "用漏洞测试流程，对这个 WEB API 按目标信号选测漏洞类型。"
  - "对这份授权源码做代码审计，只出文件:行级候选清单。"
examples_en:
  - "Use the security-assessment skill to scan these authorized domains."
  - "Apply the vulnerability testing workflow to this WEB API."
  - "Audit this authorized source code and return file-line findings."
version: 1.0.0
author: wangyi0127
---

# 信息系统安全评估

仅在已取得书面授权的评估活动中使用本流程；内部系统 / 内网测试环境 / 本地开发或测试环境
命中豁免时免书面授权（见 `references/common-authorization.md`）。使用方式：**先给任务类型，再给目标类型**，
本入口据此二维路由；二者任一不明确时先停止并确认。
本文件中的资源路径均相对于技能根目录；参考资料统一从 `references/` 加载。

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

### 第三步：按需调用能力

- **共用底座**（`references/common-*.md`，所有任务必经）：授权范围、资产与攻击面侦察、证据与定级、
  验证边界、报告与质量校验、整改跟踪；威胁建模为可选分析。
- **漏洞技术库**（`references/techniques-*.md`，按任务信号选择，30 类 / 16 个文档）：前端与目录 / URL 资源探测、
  XSS、组件供应链、访问认证、业务逻辑、注入接口、密码学缺陷、日志监控、信息泄露、客户端、DoS（默认禁用）、
  弱口令与默认凭据（凭据验证默认禁用）、未授权访问与匿名可达（只读判定）；
  AI/LLM 类：提示词注入、Agent 与模型供应链、数据隐私与隔离（模型资源滥用默认禁用）。
  索引见 `references/techniques-README.md`。

## 共用底座（references/common-*.md）

- [ ] `authorization.md` — 授权、范围校验、L0/L1/L2 分级、停止条件。
- [ ] `asset-recon.md` — 资产清单、L0/L1 侦察、攻击面清单。
- [ ] `evidence-rating.md` — 证据规范、严重性定级（初判）。
- [ ] `validation-boundary.md` — 禁止自动利用、L2 单独授权、证明即止、脱敏。
- [ ] `reporting.md` — 报告编写、攻击链还原、三层修复、质量校验。
- [ ] `remediation.md` — 整改跟踪、复测授权、复盘。
- `threat-modeling.md` — 可选分析，全程被动。

## 数据契约

- 下游只能引用上游状态为「已确认」或「已核实」的数据；「推测」「未经核实」仅作线索，
  不写入报告结论；扫描器原始输出不直接作为结论。
- 资产标识、发现编号、证据编号三方一致可回溯。
- 所有产出标「待核实」、定级标「初判」，经资产所有者确认后流转。

## 停止条件

无法核实范围、出现意外服务影响、暴露敏感数据或收到使用未批准技术的要求时，停止并通知指定联系人。
范围、时间、工具、方法任一变化，重新确认授权。

## 安全红线（所有层级通用）

- 授权优先，书面授权不明确不启动；内部系统 / 内网测试环境 / 本地开发或测试环境命中豁免时
  免书面授权，可用 L0/L1/L2 最大强度，但不得含真实数据、不得外溢到生产或外部系统。
- 不落地针对目标的执行命令、利用代码或武器化载荷；不获取 / 运行漏洞利用代码；
  不提供弱口令字典、爆破工具命令、目录爆破字典或针对目标的执行步骤。
- 非豁免的 L2 受控验证须单独书面授权 + 隔离环境 + 人工执行 + 证明即止；
  豁免环境免单独授权，保留隔离 / 证明即止 / 回滚；DoS 默认禁用。
- 凭据验证（弱口令 / 默认口令）默认禁用：授权明确允许 + 配置开关 + 授权引用 + 专门测试账户
  四项齐备才允许最小化验证；口令猜测与批量尝试一律不做，不针对真实账户、不触发账户锁定。
  未授权访问探测仅做只读认证要求判定，不读取数据、不写入、不执行服务命令、不利用可达性。
- 全部使用专门测试账户，不触碰真实用户数据；证据与报告脱敏，仅向授权接收者分享。
- 不向授权体系外的第三方模型或服务发送目标敏感数据；AI 类验证仅用测试账户与无害标记。

各流程、目标与技术文档的详细检查清单见对应文件。
