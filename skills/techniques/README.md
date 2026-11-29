---
name: techniques-index
description: 漏洞技术库索引。汇总按漏洞类型组织的可复用核查能力，供漏洞测试/渗透测试任务按需选择；含 16 类漏洞类型的分类表、信号到类型的映射规则与授权强度标注。触发场景：漏洞类型选择、按类型组织测试、技术库导航、覆盖度核对。
---

# 漏洞技术库索引

本目录按**漏洞类型**组织可复用核查能力，与按目标类型组织的 `targets/` 正交互补。
任务流程（tasks/）按需加载这里的技术文档。全部产出标「待核实」，经所有者确认后流转。

## 一、类型索引（16 类 → 9 个文档）

| 文档 | 覆盖类型 | 授权强度 |
|---|---|---|
| `frontend-directory.md` | 前端风险审计、目录资源扫描 | L0 / L1 |
| `component-supply.md` | 框架组件漏洞扫描、依赖/供应链审查 | L0 / L1 |
| `access-auth.md` | 未授权及越权、认证与会话安全 | L1 / L2 |
| `logic.md` | 业务逻辑漏洞、功能逻辑漏洞、资源滥用 | L1 / L2 |
| `injection.md` | 传统漏洞注入面、接口漏洞、请求伪造与信任边界、上传与反序列化 | L1 / L2 |
| `info-exposure.md` | 敏感信息泄露、安全配置与中间件、云原生与容器配置 | L0 / L1 |
| `client.md` | 客户端与移动端衔接 | L0 / L1 |
| `dos.md` | DoS 相关漏洞 | **L2，默认禁用** |
| `threat-modeling` | 见 `common/threat-modeling.md`（分析类，不在此目录） | 被动 |

## 二、信号 → 类型映射（按需选择）

| 观察到的信号 | 建议加载 |
|---|---|
| WEB 前端页面 / 前端框架信息 | frontend-directory、info-exposure |
| WEB 路径 / 静态资源目录 | frontend-directory |
| 版本指纹 / SBOM / 组件清单 | component-supply |
| API / OpenAPI / 端点清单 | injection、access-auth |
| 测试账户 + 权限模型 | access-auth、logic |
| 业务规则 / 金额状态流程 | logic |
| 服务端请求 / 转发 / Webhook / 缓存 | injection |
| 上传 / 文件解析 / 反序列化入口 | injection |
| 配置导出 / 中间件指纹 / 基线标准 | info-exposure |
| 云 / 容器部署 | info-exposure |
| 移动 APP | client（深度客户端转 targets/mobile） |
| 授权明确允许负载 / DoS 测试 | dos（须同时满足三项前置条件） |

## 三、选择规则

- 无信号不启用；只有「已确认」信号可作启用依据，推测项记待确认。
- L2 类型在当前级别不足时，只做 L1 探测面梳理，验证转 L2 单独授权。
- DoS 默认禁用：授权明确允许 + 配置开关 + 授权引用三项缺一不可。
- 启用清单与选择依据登记到配置并归档（见 `config/scope.example.yaml` 的 `technique_selection`）。
- 每条核查点都是「核查方法」而非攻击指令，不落地执行命令或利用代码。
