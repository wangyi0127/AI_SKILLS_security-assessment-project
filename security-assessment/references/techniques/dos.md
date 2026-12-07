---
name: technique-dos
description: 漏洞技术：DoS 相关漏洞（默认禁用）。仅当授权文件明确允许负载/DoS 测试、配置开关 allowed 为 true 且授权引用非空时，才允许 L2 低强度验证；优先静态判定，禁止分布式压测、业务高峰测试与第三方托管目标。触发场景：DoS 漏洞评估、资源耗尽缺陷核查、负载测试授权核对。
---

# 漏洞技术：DoS 相关漏洞（默认禁用）

**默认禁用。** 启用必须同时满足三项前置条件，缺一即禁用并记入启用清单。

## 启用前置（缺一不可）

- [ ] **[前置]** 授权文件明确允许负载 / DoS 测试。
- [ ] **[前置]** `references/config/scope.example.yaml` 中 `technique_selection.dos_testing.allowed: true`。
- [ ] **[前置]** `dos_testing.authorization_reference` 非空（单独授权引用）。

## 核查点（优先静态判定，避免实际打流量）

- [ ] **[L2]** 代码 / 配置层 ReDoS 模式、超时与限流缺失（静态判定优先）。
- [ ] **[L2]** 低强度、单源、非高峰时段的受控验证，须人工执行。
- [ ] **[L2]** 资源耗尽类（内存 / 磁盘 / 连接）仅登记候选面，不做破坏性验证。

## 硬红线

- 禁止分布式 / 多源压测、业务高峰时段测试、第三方托管 / CDN 目标。
- 禁止可能造成数据破坏或持久影响的操作。
- 出现任何服务异常立即停止并通知联系人；证明即止。

## 产出

标准字段（见 `references/techniques/README.md`）：技术类型、目标资产标识、观察项（脱敏）、判定要点、初判严重性、证据编号、核实状态、授权强度；另记录脆弱点、验证方式、影响范围。

配置见 `references/config/scope.example.yaml` 的 `technique_selection.dos_testing` 小节。
