---
name: techniques-index
description: 漏洞技术库索引。汇总按漏洞类型组织的可复用核查能力，供漏洞测试/渗透测试任务按需选择；含 16 类漏洞类型的分类表、信号到类型的映射规则与授权强度标注。触发场景：漏洞类型选择、按类型组织测试、技术库导航、覆盖度核对。
---

# 漏洞技术库索引

本目录按**漏洞类型**组织可复用核查能力，与按目标类型组织的 `targets/` 正交互补。
任务流程（tasks/）按需加载这里的技术文档。全部产出标「待核实」，经所有者确认后流转。

## 一、类型索引（16 类 → 8 个技术文档 + 1 个外部分析文档）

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

## 四、任务类型 → 技术启用规则

本表规定各任务**可用的技术范围与强度上限**；实际启用仍以第二节信号映射生成的启用清单为准（见 `routing-matrix.md`）。

| 任务类型 | 可启用技术 | 强度上限 | 排除项 |
|---|---|---|---|
| 漏洞扫描 | frontend-directory、component-supply、info-exposure、client（静态）；injection / access-auth 仅做 L1 探测面梳理 | L1 | 不做任何 L2；DoS 禁用 |
| 漏洞测试 | 全部技术按信号启用 | L1（L2 用例须单独授权） | DoS 默认禁用 |
| 渗透测试 | 全部技术按信号启用 | L0–L2（L2 逐项授权） | DoS 默认禁用 |

## 五、原始需求覆盖对照

最初提出的 10 类漏洞需求全部有落点；扩展的 6 类一并列出，便于覆盖度核对。

| 序号 | 漏洞类别 | 来源 | 落点文档 |
|---|---|---|---|
| 1 | 前端风险审计 | 原始 | `frontend-directory.md` |
| 2 | 目录资源扫描 | 原始 | `frontend-directory.md` |
| 3 | 框架组件漏洞扫描 | 原始 | `component-supply.md` |
| 4 | 接口漏洞测试 | 原始 | `injection.md` + `targets/api.md` |
| 5 | 未授权及越权漏洞测试 | 原始 | `access-auth.md` |
| 6 | 业务逻辑漏洞测试 | 原始 | `logic.md` |
| 7 | 功能逻辑漏洞测试 | 原始 | `logic.md` |
| 8 | 敏感信息泄露测试 | 原始 | `info-exposure.md` |
| 9 | DoS 相关漏洞测试 | 原始 | `dos.md`（默认禁用，三项前置） |
| 10 | 传统漏洞测试 | 原始 | `injection.md` |
| 11 | 认证与会话安全 | 扩展 | `access-auth.md` |
| 12 | 安全配置与中间件 | 扩展 | `info-exposure.md` |
| 13 | 请求伪造与信任边界 | 扩展 | `injection.md` |
| 14 | 云原生与容器配置 | 扩展 | `info-exposure.md` |
| 15 | 文件上传与反序列化 | 扩展 | `injection.md` |
| 16 | 客户端与移动端衔接 | 扩展 | `client.md`（深度转 `targets/mobile.md`） |

## 六、标准产出字段

所有技术产出统一包含以下最小字段（不适用项标「不适用」并说明），保证与数据契约一致：

`技术类型 / 目标资产标识 / 观察项（脱敏） / 判定要点或利用前提 / 初判严重性 / 证据编号 / 核实状态 / 授权强度`

- 初判严重性依 `common/evidence-rating.md`；证据编号依 `evidence/README.md`。
- 核实状态取「待核实 / 已核实 / 不启用」之一；未经所有者确认一律为「待核实」。
