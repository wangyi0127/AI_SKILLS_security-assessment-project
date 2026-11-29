---
name: target-mobile
description: 目标适配：移动 APP。适用于任务目标为移动应用时；规定客户端静态、动态、通信安全与分发流程的核查点与边界，后端接口测试转 API 目标。触发场景：APP 安全测试、客户端敏感信息排查、本地存储核查、移动应用渗透测试。
---

# 目标适配：移动 APP

通用流程见 `tasks/`。仅分析授权登记的应用（包名 / Bundle ID）；iOS 与 Android 分开执行。
后端接口测试转 `targets/api.md`，且须在 API 授权范围内。

## 用例域与对应技术库

| 用例域 | 技术库文档 |
|---|---|
| 硬编码密钥、导出组件、URL Scheme、客户端存储 | `techniques/frontend-directory.md`、`techniques/info-exposure.md` |
| 依赖组件版本与公告匹配 | `techniques/component-supply.md` |
| 证书校验、私有协议、SDK 外发面 | `techniques/info-exposure.md` |

## 执行要点（L1 分析 / L2 验证分级）

- **静态**（L1）：硬编码密钥 / secret / 内网地址、Android 清单属性（debuggable / allowBackup /
  networkSecurityConfig）、导出组件与权限、URL Scheme、iOS Info.plist 与 ATS、敏感串与调试开关。
- **动态**（L1，隔离环境 + 专用设备 / 模拟器）：本地存储明文敏感数据、运行日志、剪贴板 /
  截屏缓存 / 通知、备份产物；root / 越狱检测仅记录不在生产设备绕过。
- **通信**（L1）：明文端点、证书校验逻辑、私有协议识别（供 API 测试参考）、第三方 SDK 外发面。
- **分发**（L1）：签名与完整性、更新 / 热修复风险。
- **L2**：Deeplink 劫持与参数注入验证、SSL Pinning 绕过验证（须授权，隔离环境）。

## 边界

- 不分析未授权第三方应用；不重新分发修改后的安装包。
- 动态分析在隔离环境与专用设备；含真实账号的设备不接入测试。

## 检查清单

- [ ] 应用包名 / Bundle ID 已登记授权。
- [ ] 未重新分发修改包，动态分析在隔离环境专用设备。
- [ ] 本地存储与日志敏感数据已脱敏记录。
- [ ] 后端接口测试已确认在 API 授权范围内。
