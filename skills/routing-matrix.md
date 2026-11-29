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
| **漏洞扫描** | `targets/domain-ip.md` + `techniques/component-supply.md`、`info-exposure.md` / **L0–L1** / 攻击面清单、组件版本指纹、公开公告候选，全部「待核实」 | `targets/web.md` + `techniques/frontend-directory.md`、`info-exposure.md` / **L0–L1** / 前端暴露面、目录与配置文件可达性、安全响应头缺失 | `targets/api.md` + `techniques/injection.md`、`access-auth.md`（仅 L1 探测面） / **L0–L1** / 端点清单、令牌暴露面、参数校验面；不做实效验证 | `targets/mobile.md` + `techniques/client.md`、`component-supply.md` / **L0–L1** / 仅静态与配置面；**不做动态运行、不做后端接口扫描** |
| **漏洞测试** | `targets/domain-ip.md` + `techniques/component-supply.md` / **L1** / 逐组件公告匹配、版本交叉核对，适用性待核实 | `targets/web.md` + `techniques/access-auth.md`、`logic.md`、`injection.md` / **L1**（L2 须单独授权） / 越权、业务逻辑、注入探测面逐类核查 | `targets/api.md` + `techniques/access-auth.md`、`injection.md`、`logic.md` / **L1**（L2 须单独授权） / BOLA/BFLA、令牌、批量赋值、资源滥用探测面 | `targets/mobile.md` + `techniques/client.md`；后端转 `targets/api.md` / **L1** / 本地存储、导出组件、证书校验配置；后端接口须在 API 授权内 |
| **渗透测试** | `targets/domain-ip.md` + `techniques/` 按信号全选 / **L0–L2** / 攻击链视角，含受控验证与横向路径梳理（授权内） | `targets/web.md` + `techniques/` 按信号全选 / **L0–L2** / 完整用例链、L2 实效验证、攻击链还原报告 | `targets/api.md` + `techniques/` 按信号全选 / **L0–L2** / 越权链、令牌缺陷、业务逻辑链验证 | `targets/mobile.md` + `targets/api.md` / **L0–L2** / 客户端静态 + Deeplink / 证书校验 L2 验证，后端转 API |

## 二、强度上限规则（不可越级）

| 任务类型 | 强度上限 | 说明 |
|---|---|---|
| 漏洞扫描 | L1 | 广度优先、低强度；**任何情况下不做 L2**，需 PoC 确认的转「漏洞测试」或「渗透测试」流程 |
| 漏洞测试 | L1（默认） | L1 逐类核查为主；L2 用例须单独书面授权 + 隔离环境 + 人工 + 证明即止 |
| 渗透测试 | L0–L2 | 按授权强度执行；L2 不默认升级，须单独授权逐项核对 |

- **DoS（techniques/dos.md）在所有组合中默认禁用**，不因任务或目标类型改变；启用仍需三项前置齐备。
- 任何组合发现真实敏感数据或造成意外影响，立即按 `common/validation-boundary.md` 停止。

## 三、组合通则

- **加载顺序**：`tasks/` 任务流程 → 本矩阵定位组合 → `targets/` 目标适配 → `techniques/` 按需选技术 → `common/` 底座贯穿。
- **多目标组合**（如 WEB + 后端 API、APP + API）：分别加载对应 targets 文档，共用一套 common 底座与证据索引；产出在同一报告内分章节，**资产标识与证据编号跨目标唯一且可回溯**。
- **后端接口归属**：移动 APP 的后端接口一律转 `targets/api.md`，且必须落在 API 授权清单内，不得因 APP 授权而顺带测试后端。
- **技术库启用**：以 `techniques/README.md` 的信号→类型映射为准；本矩阵只规定"该组合可用哪些技术与强度上限"，不替代逐次启用清单与选择依据登记。
- **产出流转**：所有组合产出均标「待核实」、定级标「初判」，经资产所有者确认后按数据契约流转；扫描候选不得直接作为报告结论。

## 四、检查清单

- [ ] 已从总入口确定任务类型与目标类型，并在本矩阵定位到对应单元格。
- [ ] 加载文档与本单元格一致，强度未越过该任务的上限。
- [ ] DoS 保持默认禁用；L2 用例逐项具备单独授权与隔离环境。
- [ ] 多目标组合已分别加载 targets，资产标识与证据编号跨目标唯一。
- [ ] 产出标「待核实」「初判」，经所有者确认后流转。
