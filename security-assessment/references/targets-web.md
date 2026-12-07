---
name: target-web
description: 目标适配：WEB 系统。适用于任务目标为 WEB 系统链接时；规定认证会话、鉴权越权、输入类、业务逻辑、配置暴露等用例域与执行边界，具体核查项引用漏洞技术库。触发场景：WEB 渗透测试、网站安全测试、WEB 功能点测试编排。
---

# 目标适配：WEB 系统

通用流程见 `references/tasks-*.md`。本文件描述 WEB 目标的用例域与边界；逐项核查点见 `references/techniques-*.md`。

## 用例域与对应技术库

| 用例域 | 技术库文档 |
|---|---|
| 认证与会话、用户枚举 | `references/techniques-access-auth.md` |
| 授权与越权（水平 / 垂直） | `references/techniques-access-auth.md` |
| 输入类（注入面、XSS、SSRF、上传） | `references/techniques-injection.md`、`references/techniques-frontend-directory.md` |
| 业务逻辑（支付、审批、限额） | `references/techniques-logic.md` |
| 配置与暴露（错误信息、调试接口、目录列表） | `references/techniques-info-exposure.md`、`references/techniques-frontend-directory.md` |

## 执行要点（L1 探测 / L2 验证分级）

- 认证会话：登录提示一致性、验证码解耦、锁定策略、会话固定与失效、Cookie 属性、找回流程。
- 越权：低权访问管理功能、测试账户 A 访问 B 的对象，仅用测试对象 ID，比对授权矩阵。
- 输入类：先梳理反射点 / 存储点 / 注入面 / SSRF 面 / 上传校验点（L1），验证属 L2。
- 业务逻辑：与所有者确认规则后测试；流程跳步、重复提交、竞态（数据变更类属 L2）。
- 配置暴露：错误堆栈、调试接口、敏感路径、安全响应头、明文 HTTP。

## 按任务类型的适配差异

强度上限见 `references/routing-matrix.md`，本类目标在三种任务下做法不同：

- **漏洞扫描**：仅 L0/L1 前端暴露面、目录与配置文件可达性、安全响应头缺失；不做越权与数据变更验证。
- **漏洞测试**：L1 逐类核查认证会话、越权、注入面与业务逻辑探测面；验证类转 L2 单独授权。
- **渗透测试**：完整用例链，含 L2 越权 / 注入实效验证（隔离环境 + 人工）与攻击链还原报告。

## 边界

- 专门测试账户，不触碰真实用户数据；L1 遵守速率，数据变更类属 L2 须单独授权。
- L2 验证：隔离环境 + 人工 + 证明即止 + 回滚说明。
- 产出：功能点、用例域、观察、脱敏复现路径、证据编号、初判严重性，经所有者确认进报告。

## 检查清单

- [ ] 测试链接与路径均在授权边界内。
- [ ] 使用专门测试账户，未触碰真实数据。
- [ ] L2 用例有单独授权与回滚说明。
- [ ] 每个发现含脱敏复现路径与证据编号。
