---
name: routing-matrix
description: 任务类型×目标类型组合路由矩阵。当用户给出"对某目标做某任务"这类组合输入时，查本矩阵确定加载文档、强度上限与产出重点，补齐二维路由的交叉落点。触发场景：目标与任务组合路由、任务强度判定、组合覆盖核对、多目标编排。
---

# 组合路由矩阵（任务 × 目标）

总入口 `SKILL.md` 分两步确定任务与目标。本矩阵给出二者**交叉后的执行落点**：
每个组合明确该加载哪些文档、允许的最高强度、产出重点与特有约束。

## 一、组合总表

行 = 任务类型，列 = 目标类型；单元格 = 加载文档 / 强度上限 / 产出重点。

| 任务 ＼ 目标 | 域名 / IP / IP 段 | WEB 系统 | WEB API | 移动 APP |
|---|---|---|---|---|
| **漏洞扫描** | `references/targets-domain-ip.md` + `references/techniques-component-supply.md`、`techniques-info-exposure.md`、`techniques-unauth-access.md`、`techniques-weak-credential.md`（仅配置面） / **L0–L1** / 攻击面清单、组件版本指纹、公开公告候选、端口服务认证要求只读判定，全部「待核实」；不做凭据验证 | `references/targets-web.md` + `references/techniques-frontend-directory.md`、`techniques-info-exposure.md`、`techniques-unauth-access.md` / **L0–L1** / 前端暴露面、目录 / URL 资源探测与状态码判定、配置文件可达性、免认证可达面、安全响应头缺失 | `references/targets-api.md` + `references/techniques-injection.md`、`techniques-access-auth.md`（仅 L1 探测面） / **L0–L1** / 端点清单、令牌暴露面、参数校验面；不做实效验证 | `references/targets-mobile.md` + `references/techniques-client.md`、`techniques-component-supply.md` / **L0–L1** / 仅静态与配置面；**不做动态运行、不做后端接口扫描** |
| **漏洞测试** | `references/targets-domain-ip.md` + `references/techniques-component-supply.md` / **L1** / 逐组件公告匹配、版本交叉核对，适用性待核实 | `references/targets-web.md` + `references/techniques-access-auth.md`、`techniques-logic.md`、`techniques-injection.md` / **L1**（L2 须单独授权） / 越权、业务逻辑、注入探测面逐类核查 | `references/targets-api.md` + `references/techniques-access-auth.md`、`techniques-injection.md`、`techniques-logic.md` / **L1**（L2 须单独授权） / BOLA/BFLA、令牌、批量赋值、资源滥用探测面 | `references/targets-mobile.md` + `references/techniques-client.md`；后端转 `references/targets-api.md` / **L1** / 本地存储、导出组件、证书校验配置；后端接口须在 API 授权内 |
| **渗透测试** | `references/targets-domain-ip.md` + `references/techniques-*.md` 按信号全选 / **L0–L2** / 攻击链视角，含受控验证与横向路径梳理（授权内） | `references/targets-web.md` + `references/techniques-*.md` 按信号全选 / **L0–L2** / 完整用例链、L2 实效验证、攻击链还原报告 | `references/targets-api.md` + `references/techniques-*.md` 按信号全选 / **L0–L2** / 越权链、令牌缺陷、业务逻辑链验证 | `references/targets-mobile.md` + `references/targets-api.md` / **L0–L2** / 客户端静态 + Deeplink / 证书校验 L2 验证，后端转 API |

## 一·补充、扩展组合总表（新增任务与新增目标）

既有 3×4 核心表之上新增 3 个目标与 2 个任务；以下为交叉组合落点。

### 表 1b：既有任务 × 新增目标

| 任务 ＼ 目标 | AI 应用 / 大模型服务 | 微信小程序 | 云租户 / IAM |
|---|---|---|---|
| **漏洞扫描** | `references/targets-ai-app.md` + `references/techniques-llm-data-privacy.md`、`techniques-info-exposure.md` / **L0–L1** / 会话端点清单、系统提示词暴露面、知识库权限面、网关配置面；不做注入实效验证 | `references/targets-mini-program.md` + `references/techniques-client.md`、`techniques-component-supply.md` / **L0–L1** / 仅包体静态与配置面；不做动态运行、不扫后端 | `references/targets-cloud.md` + `references/techniques-info-exposure.md`、`techniques-crypto.md` / **L0–L1** / 只读配置面：公开存储、密钥暴露、IAM 粗核；不变更资源 |
| **漏洞测试** | `references/targets-ai-app.md` + `references/techniques-llm-injection.md`、`techniques-llm-agent-supply.md`、`techniques-llm-data-privacy.md` / **L1**（L2 须单独授权） / 提示词注入面、工具确认点、越权检索逐类核查 | `references/targets-mini-program.md` + `references/techniques-client.md`；后端转 `references/targets-api.md` / **L1** / 静态面、凭据处理、云函数权限配置；后端须在 API 授权内 | `references/targets-cloud.md` + `references/techniques-info-exposure.md` / **L1** / 基线逐项偏差核查、IAM 只读推演；不变更资源 |
| **渗透测试** | `references/targets-ai-app.md` + `references/techniques-*.md` 按信号全选 / **L0–L2** / 注入链、越权检索链、工具滥用链受控验证与攻击链还原 | `references/targets-mini-program.md` + `references/targets-api.md` / **L0–L2** / 客户端静态 + 云函数配置 + 后端链路（API 授权内） | `references/targets-cloud.md` + `references/techniques-info-exposure.md` / **L0–L1**（L2 须隔离环境） / 横向权限路径只读推演；资源变更类默认不启用 |

### 表 1c：新增任务 × 全部目标

- **代码审计**（全部目标，仅 L0）：输入为授权提供的源码与 SAST 报告；按信号加载 `references/techniques-*.md`
  对应文档做源码对照，产出文件:行级候选缺陷清单，全部「待核实」。
  目标侧参考：WEB / API → `injection`、`access-auth`、`xss`；APP / 小程序 → `client`；
  AI 应用 → `references/targets-ai-app.md` + `llm-*`；云租户 → IaC 模板与策略文档静态核对（不连云）；
  组件依赖 → `component-supply`；配置硬编码 → `info-exposure`。
- **基线核查**（全部目标，L0/L1 只读）：按 `references/tasks-baseline-review.md` 流程，将基线条款映射到
  目标类型后逐项核对；云租户走 `references/targets-cloud.md` 只读约束；AI 应用对照 `techniques-llm-data-privacy.md`
  的权限与留存基线；产出偏差清单标「初判」。

## 二、强度上限规则（standard 档位，不可越级）

> **优先级声明**：本表及以下所有「默认禁用 / 须单独授权」表述描述 `standard` 档位。
> 显式声明 `profile: internal_lab`（内网接入测试环境）时，按
> `references/common-environment-profile.md` 第三节映射表**整体覆盖**：全部组合按 L0–L2
> 最大强度执行，不受本表上限约束；免书面授权与单独 L2 授权、默认禁用项整体放开；
> **DoS 仍须单独确认提醒**。各 `targets-*.md` 与 `techniques-*.md` 中的同类表述同步受该档位覆盖。

| 任务类型 | 强度上限 | 说明 |
|---|---|---|
| 漏洞扫描 | L1 | 广度优先、低强度；**`standard` 档位不做 L2**，需 PoC 确认的转「漏洞测试」或「渗透测试」流程 |
| 漏洞测试 | L1（默认） | L1 逐类核查为主；L2 用例须单独书面授权 + 隔离环境 + 人工 + 证明即止 |
| 渗透测试 | L0–L2 | 按授权强度执行；L2 不默认升级，须单独授权逐项核对 |
| 代码审计 | L0 | 全被动静态审计；不执行目标代码、不连接目标环境；产出候选缺陷清单「待核实」 |
| 基线核查 | L0/L1 | 全程只读；不变更任何配置或资源；偏差清单标「初判」 |

- **`internal_lab` 最高授权档位**：内部系统 / 内网接入测试环境 / 本地开发或测试环境，
  且显式声明 `profile: internal_lab` 的（五项核实为登记 / 风险提示项，不通过不降级），
  按 `references/common-environment-profile.md` 最高授权执行：免书面授权与单独 L2 授权、
  全部组合 L0–L2 最大强度、不受上表上限约束；侵入式验证、L2 受控验证、凭据验证、
  模型资源滥用、未授权访问探测启用、复测、技术库全量启用等默认禁用项整体放开。
- **DoS 例外**：DoS（`references/techniques-dos.md`）在**任何组合、任何档位**均保持默认禁用，
  须单独弹出确认提醒并取得明确确认后方可执行；未确认或拒绝不影响其余组合按最高档位运行。
- `standard` 档位下：**DoS** 在所有组合中默认禁用，启用仍需三项前置齐备；
  **模型资源滥用**（`references/techniques-llm-data-privacy.md`）同默认禁用，比照 DoS 三项前置；
  测试请求遵守限速与 token 上限。
- `standard` 档位下：**凭据验证**（`references/techniques-weak-credential.md`）在所有组合中默认禁用：
  授权明确允许 + 配置开关 + 授权引用 + 专门测试账户四项齐备才允许最小化验证；
  前述 `standard` 档位下，漏洞扫描 / 代码审计 / 基线核查组合不做，仅保留口令策略与默认凭据的配置面核查。
  `internal_lab` 档位放开后仍保留测试账户 / 极小次数 / 限速 / 证明即止 / 脱敏。
- **未授权访问探测（references/techniques-unauth-access.md）在所有组合、所有档位中仅做只读认证要求判定**：
  不读取 / 不复制数据、不写入、不执行服务命令、不利用匿名可达性；目录 / URL 资源探测
  （references/techniques-frontend-directory.md）只登记路径与状态码，不下载含敏感数据的内容。
  档位放开的是启用开关，不改变本条只读红线。
- **AI 应用与小程序的后端接口一律转 `references/targets-api.md`**，且必须落在 API 授权清单内。
- 任何组合发现真实敏感数据或造成意外影响，立即按 `references/common-validation-boundary.md` 停止。

## 三、组合通则

- **加载顺序**：`references/tasks-*.md` 任务流程 → 本矩阵定位组合 → `references/targets-*.md` 目标适配 → `references/techniques-*.md` 按需选技术 → `references/common-*.md` 底座贯穿。
- **多目标组合**（如 WEB + 后端 API、APP + API）：分别加载对应 targets 文档，共用一套 common 底座与证据索引；产出在同一报告内分章节，**资产标识与证据编号跨目标唯一且可回溯**。
- **后端接口归属**：移动 APP 的后端接口一律转 `references/targets-api.md`，且必须落在 API 授权清单内，不得因 APP 授权而顺带测试后端。
- **技术库启用**：以 `references/techniques-README.md` 的信号→类型映射为准；本矩阵只规定"该组合可用哪些技术与强度上限"，不替代逐次启用清单与选择依据登记。
- **产出流转**：所有组合产出均标「待核实」、定级标「初判」，经资产所有者确认后按数据契约流转；扫描候选不得直接作为报告结论。

## 四、检查清单

- [ ] 已从总入口确定任务类型与目标类型，并在本矩阵定位到对应单元格。
- [ ] 加载文档与本单元格一致，强度未越过该任务的上限（`internal_lab` 档位按映射表放开，不受上限约束）。
- [ ] 已完成第 0 步档位判定；`internal_lab` 五项核实已登记留痕（不通过不降级），映射表已整体套用。
- [ ] DoS 保持默认禁用，或已单独确认提醒并登记结论；L2 用例具备隔离环境 / 人工执行 /
      证明即止 / 回滚说明（`standard` 档位另需单独书面授权）。
- [ ] 多目标组合已分别加载 targets，资产标识与证据编号跨目标唯一。
- [ ] 产出标「待核实」「初判」，经所有者确认后流转。
- [ ] 代码审计全程 L0 未执行目标代码；基线核查未变更任何配置或资源。
- [ ] AI 类组合遵守数据边界：未向第三方模型发送目标敏感数据，未落地越狱模板。
