---
name: task-penetration-testing
description: 任务流程：渗透测试。适用于用户明确任务类型为"渗透测试"时；按 PTES 式六阶段编排完整链路，含威胁建模、按目标类型的漏洞测试、受控验证（L2 单独授权）与攻击链还原报告。触发场景：渗透测试、渗透测试规划、攻击链还原、全链路测试编排。
---

# 任务流程：渗透测试

用户任务类型 = 渗透测试时进入本流程。目标：全链路、攻击链视角、含受控验证与渗透报告。

## 六阶段编排（PTES 式）

1. **前期交互与授权** — `references/common-authorization.md`，确认范围与 L0/L1/L2 分级。
2. **信息收集与攻击面梳理** — `references/common-asset-recon.md`。
3. **威胁建模（可选）** — `references/common-threat-modeling.md`，产出威胁清单作优先级线索。
4. **漏洞分析** — 按目标类型加载 `references/targets-*.md`：
   - 组件 / 服务 → `references/techniques-component-supply.md`；
   - WEB → `references/targets-web.md`；API → `references/targets-api.md`；APP → `references/targets-mobile.md`。
5. **受控验证** — 走 `references/common-validation-boundary.md`；L2 须单独书面授权 + 隔离环境人工执行，证明即止。
6. **报告** — `references/common-reporting.md`，含攻击链还原、脱敏复现路径与三层修复建议。

## 目标类型路由

| 目标类型 | 加载文档 |
|---|---|
| 域名 / IP / IP 段 | `references/targets-domain-ip.md` + `references/techniques-*.md` 对应漏洞类型 |
| WEB 系统 | `references/targets-web.md` |
| WEB API | `references/targets-api.md` |
| 移动 APP | `references/targets-mobile.md`（后端接口转 API） |

## 边界

- 全程遵守授权分级；L2 不默认升级；专门测试账户，不触碰真实用户数据。
- 不落地执行命令、利用代码或武器化载荷；所有发现标「待核实」，经所有者确认进报告。
- 意外影响即停并通知联系人。

配置见 `references/config-scope.example.yaml` 的 `task_profile.penetration_testing` 小节。

## 检查清单

- [ ] 六阶段已按顺序编排，授权强度与目标路由已确认。
- [ ] 各目标类型已加载对应 targets 文档，测试账户就绪。
- [ ] L2 动作均有单独授权并在隔离环境执行，含回滚说明。
- [ ] 攻击链与证据编号一一对应，报告经质量校验。
