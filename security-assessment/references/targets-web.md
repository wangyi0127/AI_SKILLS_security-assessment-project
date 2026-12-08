---
name: target-web
description: "目标适配：WEB 系统。适用于任务目标为 WEB 系统链接时；规定认证会话、弱口令与默认凭据、鉴权越权、输入类、目录 / URL 资源探测、免认证可达面、业务逻辑、配置暴露等用例域与执行边界，具体核查项引用漏洞技术库。触发场景：WEB 渗透测试、网站安全测试、WEB 功能点测试编排。"
---

# 目标适配：WEB 系统

> **档位说明**：本文件中「默认禁用 / 须单独授权 / 四项前置 / 仅 L0/L1 / 不做实效验证」等表述描述
> `standard` 档位；命中 `internal_lab` 最高授权档位时，按 `references/common-environment-profile.md`
> 第三节映射表整体覆盖（免书面授权与单独 L2 授权、强度上限放开、默认禁用项放开），**DoS 仍须单独
> 确认提醒**；显式声明 `profile: internal_lab` 即生效，五项核实为登记 / 风险提示项，不通过不降级；
> 档位不覆盖的操作底线见该文档第五节。

通用流程见 `references/tasks-*.md`。本文件描述 WEB 目标的用例域与边界；逐项核查点见 `references/techniques-*.md`。

## 用例域与对应技术库

| 用例域 | 技术库文档 |
|---|---|
| 认证与会话、用户枚举 | `references/techniques-access-auth.md` |
| 弱口令与默认凭据（登录入口、口令策略） | `references/techniques-weak-credential.md`（凭据验证默认禁用） |
| 授权与越权（水平 / 垂直） | `references/techniques-access-auth.md` |
| 输入类（注入面、XSS、SSRF、上传） | `references/techniques-injection.md`、`references/techniques-frontend-directory.md` |
| 业务逻辑（支付、审批、限额） | `references/techniques-logic.md` |
| 目录 / URL 资源探测、敏感路径与备份文件 | `references/techniques-frontend-directory.md` |
| 免认证可达的后台 / 控制台 / 接口文档 / 目录资源 | `references/techniques-unauth-access.md` |
| 配置与暴露（错误信息、调试接口、目录列表） | `references/techniques-info-exposure.md`、`references/techniques-frontend-directory.md` |

## 执行要点（L1 探测 / L2 验证分级）

- 认证会话：登录提示一致性、验证码解耦、锁定策略、会话固定与失效、Cookie 属性、找回流程。
- 弱口令：仅做口令策略 / 默认凭据配置面核查与登录防护面登记（L0/L1）；任何口令猜测、批量尝试默认禁用，
  须四项前置齐备才允许最小化验证，且只用测试账户、不触发账户锁定（见 `references/techniques-weak-credential.md`）。
- 越权：低权访问管理功能、测试账户 A 访问 B 的对象，仅用测试对象 ID，比对授权矩阵。
- 输入类：先梳理反射点 / 存储点 / 注入面 / SSRF 面 / 上传校验点（L1），验证属 L2。
- 目录 / URL 资源探测：按资源分类逐类登记路径与状态码，识别软 404 / 通配重定向等误报；
  只登记可访问性与类型，不下载含真实敏感数据的内容（见 `references/techniques-frontend-directory.md`）。
- 业务逻辑：与所有者确认规则后测试；流程跳步、重复提交、竞态（数据变更类属 L2）。
- 配置暴露：错误堆栈、调试接口、敏感路径、安全响应头、明文 HTTP；免认证可达面判定见
  `references/techniques-unauth-access.md`（只读）。

## 按任务类型的适配差异

强度上限见 `references/routing-matrix.md`，本类目标在三种任务下做法不同：

- **漏洞扫描**：仅 L0/L1 前端暴露面、目录 / URL 资源探测、配置文件可达性、安全响应头缺失、
  口令策略与免认证可达的配置面判定；不做越权、数据变更与任何凭据验证。
- **漏洞测试**：L1 逐类核查认证会话、越权、注入面与业务逻辑探测面；验证类转 L2 单独授权；
  凭据验证仍按四项前置默认禁用。
- **渗透测试**：完整用例链，含 L2 越权 / 注入实效验证（隔离环境 + 人工）与攻击链还原报告；
  弱口令验证仅在四项前置齐备时纳入，且不针对真实账户。

## 边界

- 专门测试账户，不触碰真实用户数据；L1 遵守速率，数据变更类属 L2 须单独授权。
- L2 验证：隔离环境 + 人工 + 证明即止 + 回滚说明。
- 产出：功能点、用例域、观察、脱敏复现路径、证据编号、初判严重性，经所有者确认进报告。

## 检查清单

- [ ] 测试链接与路径均在授权边界内。
- [ ] 使用专门测试账户，未触碰真实数据。
- [ ] L2 用例有单独授权与回滚说明。
- [ ] 每个发现含脱敏复现路径与证据编号。
