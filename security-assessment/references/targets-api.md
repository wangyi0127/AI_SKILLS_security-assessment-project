---
name: target-api
description: 目标适配：WEB API。适用于任务目标为 API 端点时；规定令牌、越权、输入、资源滥用、业务逻辑、版本边界等用例域与执行边界，具体核查点引用漏洞技术库。触发场景：API 安全测试、接口越权排查、JWT/OAuth 缺陷核查、API 用例编排。
---

# 目标适配：WEB API

> **档位说明**：本文件中「默认禁用 / 须单独授权 / 四项前置 / 仅 L0/L1 / 不做实效验证」等表述描述
> `standard` 档位；命中 `internal_lab` 最高授权档位时，按 `references/common-environment-profile.md`
> 第三节映射表整体覆盖（免书面授权与单独 L2 授权、强度上限放开、默认禁用项放开），**DoS 仍须单独
> 确认提醒**；显式声明 `profile: internal_lab` 即生效，五项核实为登记 / 风险提示项，不通过不降级；
> 档位不覆盖的操作底线见该文档第五节。

通用流程见 `references/tasks-*.md`。本文件描述 API 目标用例域与边界；逐项核查点见 `references/techniques-*.md`。
输入为授权的 API 端点清单（含版本与文档，如 OpenAPI）；未列入的端点不测。

## 用例域与对应技术库

| 用例域 | 技术库文档 |
|---|---|
| 认证与令牌（JWT / OAuth / API Key） | `references/techniques-access-auth.md` |
| 授权与越权（BOLA 对象级 / 功能级） | `references/techniques-access-auth.md` |
| 输入类（批量赋值、类型混淆、注入面、GraphQL） | `references/techniques-injection.md` |
| 资源滥用（限速、分页枚举、批量导出） | `references/techniques-logic.md` |
| 业务逻辑（金额、状态机、幂等） | `references/techniques-logic.md` |
| 接口特有缺陷 | `references/techniques-injection.md` |

## 执行要点（L1 探测 / L2 验证分级）

- 令牌：未携带令牌的 401/403 语义、JWT 算法与 kid（记录）、OAuth redirect_uri / state / scope、
  令牌注销刷新后失效、凭证暴露面；伪造验证属 L2。
- 越权：BOLA 用测试对象 ID，不枚举真实 ID 空间；功能级越权逐端点记录；比对权限矩阵。
- 输入：JSON/XML 解析特征、批量赋值回显、类型混淆与参数污染、GraphQL 内省与复杂度；验证属 L2。
- 资源滥用：低频探测限速阈值（不压测）、分页与批量导出量级、错误信息暴露。
- 业务逻辑：与所有者确认规则后测试；负数/超卖、状态机跳变、幂等、优惠逻辑（变更类属 L2）。
- 版本边界：授权版本之外的旧端点可达则记「范围外观察项」并报告，不继续测试。

## 按任务类型的适配差异

强度上限见 `references/routing-matrix.md`，本类目标在三种任务下做法不同：

- **漏洞扫描**：仅 L0/L1 端点清单、令牌暴露面与参数校验面；枚举严格限速，不做实效验证。
- **漏洞测试**：L1 逐项核查 BOLA/BFLA、JWT/OAuth、批量赋值与资源滥用；只用测试对象 ID，不枚举真实 ID 空间。
- **渗透测试**：含可控越权链与业务逻辑链的 L2 验证（单独授权 + 隔离环境），并纳入攻击链还原。

## 边界

- 枚举类严格限速，只用测试账户对象，不触碰真实用户数据。
- L2 验证须单独书面授权；记录脱敏请求 / 响应摘要，证明即止。

## 检查清单

- [ ] 端点与版本在授权清单内；旧版本端点已按范围外处理。
- [ ] 越权仅用测试对象 ID，枚举严格限速。
- [ ] L2 用例有单独授权，发现含脱敏请求 / 响应证据。
