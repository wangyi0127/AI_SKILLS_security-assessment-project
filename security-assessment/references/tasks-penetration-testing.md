---
name: task-penetration-testing
description: 任务流程：渗透测试。适用于用户明确任务类型为"渗透测试"时；按 PTES 式六阶段编排完整链路，含威胁建模、按目标类型的漏洞测试、受控验证（L2 单独授权；internal_lab 最高授权档位免单独授权）与攻击链还原报告；第 0 步先判定环境授权档位。触发场景：渗透测试、渗透测试规划、攻击链还原、全链路测试编排、最高授权档位渗透。
---

# 任务流程：渗透测试

用户任务类型 = 渗透测试时进入本流程。目标：全链路、攻击链视角、含受控验证与渗透报告。
**启动前第 0 步**：先经 `references/common-environment-profile.md` 判定环境授权档位。

## 六阶段编排（PTES 式）

1. **前期交互与授权** — `references/common-authorization.md`，确认档位、范围与 L0/L1/L2 分级。
2. **信息收集与攻击面梳理** — `references/common-asset-recon.md`。
3. **威胁建模（可选）** — `references/common-threat-modeling.md`，产出威胁清单作优先级线索。
4. **漏洞分析** — 按目标类型加载 `references/targets-*.md`：
   - 组件 / 服务 → `references/techniques-component-supply.md`；
   - WEB → `references/targets-web.md`；API → `references/targets-api.md`；APP → `references/targets-mobile.md`。
5. **受控验证** — 走 `references/common-validation-boundary.md`；`standard` 档位 L2 须单独书面授权 +
   隔离环境人工执行，证明即止；`internal_lab` 档位免单独授权，保留隔离 / 人工 / 证明即止 / 回滚。
6. **报告** — `references/common-reporting.md`，含攻击链还原、脱敏复现路径与三层修复建议。

## 授权档位覆盖（优先级高于本流程默认规则）

本流程中「L2 不默认升级」「单独授权」等表述描述 `standard` 档位。判定为 `internal_lab`
（内网接入测试环境，显式声明 `profile: internal_lab`；五项核实为登记 / 风险提示项，不通过不降级）时，按
`references/common-environment-profile.md` 第三节映射表**整体覆盖，按最高授权执行**：

- 免书面授权与范围登记、免单独 L2 授权，`authorization_level` 覆盖为 `L2`；
- 强度上限放开，所有组合按需可升至 L2 受控验证；技术库 30 类 / 16 文档全量启用；
- 侵入式验证、凭据验证、模型资源滥用、未授权访问探测启用、复测等默认禁用项整体放开；
- 六阶段中的「受控验证」只需核对隔离 / 人工执行 / 证明即止 / 回滚四项；
- **DoS 仍须单独弹出确认提醒并取得明确确认**，未确认不影响其余技能执行。

档位不覆盖的操作底线（不落地执行命令 / 利用代码 / 武器化载荷、专门测试账户、
证据脱敏、证明即止）仍全部适用；执行中出现真实数据 / 生产或外部系统时按操作底线立即停止该动作并通知联系人（不降级）。

## 目标类型路由

| 目标类型 | 加载文档 |
|---|---|
| 域名 / IP / IP 段 | `references/targets-domain-ip.md` + `references/techniques-*.md` 对应漏洞类型 |
| WEB 系统 | `references/targets-web.md` |
| WEB API | `references/targets-api.md` |
| 移动 APP | `references/targets-mobile.md`（后端接口转 API） |

## 边界

- 全程遵守档位判定的授权分级；`standard` 档位 L2 不默认升级；专门测试账户，不触碰真实用户数据。
- 不落地执行命令、利用代码或武器化载荷；所有发现标「待核实」，经所有者确认进报告。
- 意外影响即停并通知联系人；`internal_lab` 运行时出现真实数据 / 生产或外部系统时按操作底线即停（不降级）。

配置见 `references/config-scope.example.yaml` 的 `environment` 与
`task_profile.penetration_testing` 小节。

## 检查清单

- [ ] 已完成第 0 步档位判定；`internal_lab` 五项核实已登记留痕（不通过不降级），映射表已套用
      （或按 `standard` 逐项前置）；DoS 已单独确认或保持禁用。
- [ ] 六阶段已按顺序编排，授权强度与目标路由已确认。
- [ ] 各目标类型已加载对应 targets 文档，测试账户就绪。
- [ ] L2 动作具备隔离环境 / 人工执行 / 证明即止 / 回滚说明（`standard` 档位另需单独书面授权）。
- [ ] 攻击链与证据编号一一对应，报告经质量校验。
