---
name: technique-dos
description: "漏洞技术：DoS 相关漏洞（默认禁用，任何授权档位均不自动放开）。standard 档位须授权文件明确允许、配置开关 allowed 为 true 且授权引用非空；internal_lab 最高授权档位下仍须单独弹出确认提醒并取得明确确认（environment.dos_confirmation: confirmed）后方可执行 L2 低强度验证。优先静态判定，禁止分布式压测、业务高峰测试与第三方托管目标。触发场景：DoS 漏洞评估、资源耗尽缺陷核查、DoS 确认提醒、授权档位核对。"
---

# 漏洞技术：DoS 相关漏洞（默认禁用 · 唯一档位例外）

**默认禁用，且不随 `internal_lab` 最高授权档位自动放开。** 这是
`references/common-environment-profile.md` 中唯一保留确认项的操作。

> **档位说明**：显式声明 `profile: internal_lab` 即按最高授权档位生效；启动前五项核实为
> 登记 / 风险提示项，结论为 false / 留空 / 无法确认时**不降级、不停止**，只标注风险提示。
> 本文件「默认禁用 / 须单独授权 / 三项前置」表述描述 `standard` 档位；档位不覆盖的操作底线
> 见 `references/common-environment-profile.md` 第五节。

## 启用前置（standard 档位，缺一不可）

- [ ] **[前置]** 授权文件明确允许负载 / DoS 测试。
- [ ] **[前置]** `references/config-scope.example.yaml` 中 `technique_selection.dos_testing.allowed: true`。
- [ ] **[前置]** `technique_selection.dos_testing.authorization_reference` 非空（单独授权引用）。

## 最高授权档位下的确认提醒（internal_lab）

`internal_lab` 档位下免书面授权与单独授权引用，但 DoS **仍须单独弹出一次确认提醒**，
说明下列内容并取得用户明确确认：

- [ ] 目标虽为内网测试环境，但 DoS 可能造成靶场自身不可用、影响同网段其他测试系统或共享资源。
- [ ] 仅允许低强度、单源、非高峰时段、人工执行、证明即止。
- [ ] 禁止分布式 / 多源压测、第三方托管 / CDN 目标、可能造成数据破坏或持久影响的操作。
- [ ] 出现任何服务异常立即停止并通知联系人。

- [ ] **[确认]** 用户明确确认后，将 `environment.dos_confirmation` 置为 `confirmed`，
      并把 `technique_selection.dos_testing.allowed` 置 `true`；登记确认人、确认时间与确认结论。
- [ ] 未确认或拒绝（`declined`）时保持禁用，**其余技能照常按最高档位执行**，不整体降级。
- [ ] 确认结论写入证据索引（`references/evidence-README.md`）与报告「授权与档位」章节。

## 核查点（优先静态判定，避免实际打流量）

- [ ] **[L2]** 代码 / 配置层 ReDoS 模式、超时与限流缺失（静态判定优先）。
- [ ] **[L2]** 低强度、单源、非高峰时段的受控验证，须人工执行。
- [ ] **[L2]** 资源耗尽类（内存 / 磁盘 / 连接）仅登记候选面，不做破坏性验证。

## 硬红线

- 禁止分布式 / 多源压测、业务高峰时段测试、第三方托管 / CDN 目标。
- 禁止可能造成数据破坏或持久影响的操作。
- 出现任何服务异常立即停止并通知联系人；证明即止。
- `manual_only` 不得改为 false；**任何授权档位均不自动启用**。

## 产出

标准字段（见 `references/techniques-README.md`）：技术类型、目标资产标识、观察项（脱敏）、
判定要点、初判严重性、证据编号、核实状态、授权强度；另记录脆弱点、验证方式、影响范围、
授权档位与 DoS 确认结论。

配置见 `references/config-scope.example.yaml` 的 `environment.dos_confirmation` 与
`technique_selection.dos_testing` 小节；档位规则见 `references/common-environment-profile.md`。
