---
name: techniques-index
description: "漏洞技术库索引。汇总按漏洞类型组织的可复用核查能力，供漏洞测试/渗透测试/代码审计/基线核查任务按需选择；含 30 类漏洞类型的分类表、信号到类型的映射规则与授权强度标注。触发场景：漏洞类型选择、按类型组织测试、技术库导航、覆盖度核对。"
---

# 漏洞技术库索引

本目录按**漏洞类型**组织可复用核查能力，与按目标类型组织的 `references/targets-*.md` 正交互补。
任务流程（references/tasks-*.md）按需加载这里的技术文档。全部产出标「待核实」，经所有者确认后流转。

> 命名约定：信号映射表中的技术 ID 不带 `.md`，对应 `references/techniques-<ID>.md`；
> 本文件表格中带 `.md` 的名称均为 `references/` 下的真实文件名。

## 一、类型索引（30 类 → 16 个技术文档 + 1 个外部分析文档）

| 文档 | 覆盖类型 | 授权强度 |
|---|---|---|
| `techniques-frontend-directory.md` | 前端风险审计、目录 / URL 资源探测 | L0 / L1 |
| `techniques-xss.md` | 跨站脚本（反射型 / 存储型 / DOM 型） | L1 / L2 |
| `techniques-component-supply.md` | 框架组件漏洞扫描、依赖/供应链审查 | L0 / L1 |
| `techniques-access-auth.md` | 未授权及越权、认证与会话安全 | L1 / L2 |
| `techniques-logic.md` | 业务逻辑漏洞、功能逻辑漏洞、资源滥用 | L1 / L2 |
| `techniques-injection.md` | 传统注入面、文件包含与路径穿越、接口漏洞、请求伪造与信任边界、上传与反序列化 | L1 / L2 |
| `techniques-crypto.md` | 密码学缺陷与敏感数据保护（TLS / 证书 / 弱算法 / 随机数 / 密钥管理） | L0 / L2 |
| `techniques-logging-monitoring.md` | 安全日志与监控缺陷 | L0 / L1 |
| `techniques-info-exposure.md` | 敏感信息泄露、安全配置与中间件、云原生与容器配置 | L0 / L1 |
| `techniques-client.md` | 客户端与移动端衔接 | L0 / L1 |
| `techniques-dos.md` | DoS 相关漏洞 | **L2，默认禁用** |
| `techniques-weak-credential.md` | 弱口令与默认凭据（WEB 应用 / 端口服务） | L0 / L1 核查；**验证默认禁用** |
| `techniques-unauth-access.md` | 未授权访问与匿名可达（端口服务 / WEB 资源） | L0 / L1（只读判定） |
| `techniques-llm-injection.md` | 提示词注入（直接 / 间接）、越狱与目标劫持、输出操纵 | L1 / L2 |
| `techniques-llm-agent-supply.md` | Agent 工具调用与过度代理、插件 / MCP / 模型供应链 | L1 / L2 |
| `techniques-llm-data-privacy.md` | RAG 与知识库越权检索、训练 / 记忆 / 上下文泄露、多租户隔离、模型资源滥用 | L0 / L1（资源滥用默认禁用） |
| `references/common-threat-modeling.md` | 威胁建模（分析类，不在此目录） | 被动 |

> 表中「默认禁用」标注描述 `standard` 档位；命中 `internal_lab` 最高授权档位时按
> `references/common-environment-profile.md` 第三节映射表整体放开（全量启用 30 类 / 16 文档、
> L2 免单独授权、凭据验证与模型资源滥用放开），**DoS 仍须单独确认提醒**。

## 二、信号 → 类型映射（按需选择）

| 观察到的信号 | 建议加载 |
|---|---|
| WEB 前端页面 / 前端框架信息 | frontend-directory、info-exposure |
| 用户输入回显 / 富文本 / DOM 操作 | xss |
| WEB 路径 / 静态资源目录 / 备份与配置文件 / 管理入口 | frontend-directory、unauth-access |
| 接口文档 / 调试与监控端点 / 目录列表 | frontend-directory、unauth-access、info-exposure |
| 版本指纹 / SBOM / 组件清单 | component-supply |
| API / OpenAPI / 端点清单 | injection、access-auth |
| 测试账户 + 权限模型 | access-auth、logic |
| 业务规则 / 金额状态流程 | logic |
| 验证码 / OTP / 令牌机制 | access-auth、injection |
| 登录入口 / 口令策略 / 锁定与多因素配置 | weak-credential（策略面）、access-auth |
| 出厂默认账户 / 设备与中间件默认凭据公告 | weak-credential、component-supply |
| 带认证服务端口 / 数据库 / 缓存 / 消息队列 / 远程管理 | weak-credential、unauth-access |
| 免认证可达的后台 / 控制台 / 运维端点 / 对象存储 | unauth-access、info-exposure |
| 服务端请求 / 转发 / Webhook / 缓存 | injection |
| 上传 / 文件解析 / 反序列化入口 | injection |
| TLS / 证书 / 弱算法 / 密钥配置线索 | crypto |
| 日志样本 / 监控配置 / 告警说明 | logging-monitoring |
| 配置导出 / 中间件指纹 / 基线标准 | info-exposure |
| 云 / 容器部署 | info-exposure |
| 子域解析记录 / DNS 配置 | `references/targets-domain-ip.md`（子域接管 / DNS 面） |
| 移动 APP | client（深度客户端转 `references/targets-mobile.md`） |
| 授权明确允许负载 / DoS 测试 | `techniques-dos.md`（`standard` 档位须三项前置；`internal_lab` 档位须单独确认提醒） |
| 会话接口 / System Prompt 线索 / 模型输出进入渲染或执行 | llm-injection |
| 工具 / 插件 / MCP 清单 / Agent 编排 | llm-agent-supply |
| 知识库 / RAG / 会话记忆 / 多租户线索 | llm-data-privacy |
| 小程序包体 / AppID | client（深度客户端转 `references/targets-mini-program.md`） |
| 云账号 / IaC 模板 / IAM 线索 | info-exposure + `references/targets-cloud.md` |

## 三、选择规则

> **优先级**：本文件第二至第五节中「默认禁用 / 须单独授权 / 三项前置」表述描述 `standard` 档位；
> 命中 `internal_lab` 时按 `references/common-environment-profile.md` 第三节映射表整体覆盖：
> `enabled_techniques` 全量启用、选择依据登记为「`internal_lab` 最高授权档位」、L2 免单独授权、
> 凭据验证与模型资源滥用放开；**DoS 仍须单独确认提醒**。

- 无信号不启用；只有「已确认」信号可作启用依据，推测项记待确认。
- L2 类型在当前级别不足时，只做 L1 探测面梳理，验证转 L2 单独授权。
- `standard` 档位 DoS 默认禁用：授权明确允许 + 配置开关 + 授权引用三项缺一不可；`internal_lab` 档位须单独确认提醒。
- **凭据验证（weak-credential）默认禁用**：授权明确允许 + 配置开关 + 授权引用 + 专门测试账户四项缺一不可；
  前置缺失时只做 L0/L1 策略与配置面核查，不做任何口令猜测或批量尝试。
- **未授权访问（unauth-access）全程只读判定**：确认是否要求认证 / 是否疑似匿名可达，
  不读取数据、不写入、不执行服务命令、不利用可达性。
- 启用清单与选择依据登记到配置并归档（见 `references/config-scope.example.yaml` 的 `technique_selection`）。
- 每条核查点都是「核查方法」而非攻击指令，不落地执行命令、利用代码或可复用越狱提示词模板；
  本库不提供弱口令字典、爆破工具命令、目录爆破字典或针对目标的执行步骤。
- AI 类验证仅用测试账户与无害标记，不向授权体系外的第三方模型发送目标敏感数据。

## 四、任务类型 → 技术启用规则

本表规定各任务**可用的技术范围与强度上限**；实际启用仍以第二节信号映射生成的启用清单为准（见 `references/routing-matrix.md`）。

| 任务类型 | 可启用技术 | 强度上限 | 排除项 |
|---|---|---|---|
| 漏洞扫描 | frontend-directory、component-supply、info-exposure、crypto（配置面）、logging-monitoring（样本面）、client（静态）、weak-credential（策略/配置面）、unauth-access（只读判定）；xss / injection / access-auth 仅做 L1 探测面梳理 | L1 | 不做任何 L2；DoS 禁用；凭据验证禁用 |
| 漏洞测试 | 全部技术按信号启用 | L1（L2 用例须单独授权） | DoS 默认禁用；凭据验证默认禁用 |
| 渗透测试 | 全部技术按信号启用 | L0–L2（L2 逐项授权） | DoS 默认禁用；凭据验证须四项前置 |
| 代码审计 | 全部技术仅作源码静态对照，不连接目标环境 | L0 | 不执行目标代码；DoS / 凭据验证禁用 |
| 基线核查 | info-exposure、crypto、logging-monitoring、weak-credential（口令策略配置面） | L0/L1 | 不变更配置；DoS / 凭据验证禁用 |

## 五、原始需求覆盖对照

最初提出的 10 类漏洞需求全部有落点；扩展的 6 类、基于 OWASP / 常见渗透场景补充的 4 类、
按 AI 应用扩展需求新增的 8 类（21–28），以及本轮按「目录 / URL 资源探测、弱口令、未授权访问」
补充的 2 类（29–30）一并列出，便于覆盖度核对。类别 2「目录资源扫描」在本轮强化为
「目录 / URL 资源探测」（新增路径枚举与状态码判定），不重复编号。

| 序号 | 漏洞类别 | 来源 | 落点文档 |
|---|---|---|---|
| 1 | 前端风险审计 | 原始 | `techniques-frontend-directory.md` |
| 2 | 目录 / URL 资源探测（本轮强化） | 原始 | `techniques-frontend-directory.md` |
| 3 | 框架组件漏洞扫描 | 原始 | `techniques-component-supply.md` |
| 4 | 接口漏洞测试 | 原始 | `techniques-injection.md` + `references/targets-api.md` |
| 5 | 未授权及越权漏洞测试 | 原始 | `techniques-access-auth.md` |
| 6 | 业务逻辑漏洞测试 | 原始 | `techniques-logic.md` |
| 7 | 功能逻辑漏洞测试 | 原始 | `techniques-logic.md` |
| 8 | 敏感信息泄露测试 | 原始 | `techniques-info-exposure.md` |
| 9 | DoS 相关漏洞测试 | 原始 | `techniques-dos.md`（默认禁用，三项前置） |
| 10 | 传统漏洞测试 | 原始 | `techniques-injection.md` |
| 11 | 认证与会话安全 | 扩展 | `techniques-access-auth.md` |
| 12 | 安全配置与中间件 | 扩展 | `techniques-info-exposure.md` |
| 13 | 请求伪造与信任边界 | 扩展 | `techniques-injection.md` |
| 14 | 云原生与容器配置 | 扩展 | `techniques-info-exposure.md` |
| 15 | 文件上传与反序列化 | 扩展 | `techniques-injection.md` |
| 16 | 客户端与移动端衔接 | 扩展 | `techniques-client.md`（深度转 `references/targets-mobile.md`） |
| 17 | 跨站脚本 XSS（反射 / 存储 / DOM） | 补充 | `techniques-xss.md` |
| 18 | 密码学缺陷与敏感数据保护 | 补充 | `techniques-crypto.md` |
| 19 | 安全日志与监控缺陷 | 补充 | `techniques-logging-monitoring.md` |
| 20 | 文件包含与路径穿越 | 补充 | `techniques-injection.md` |
| 21 | 提示词注入（直接 / 间接） | AI 扩展 | `techniques-llm-injection.md` |
| 22 | 越狱与目标劫持 | AI 扩展 | `techniques-llm-injection.md` |
| 23 | 输出操纵 | AI 扩展 | `techniques-llm-injection.md` |
| 24 | Agent 工具调用与过度代理 | AI 扩展 | `techniques-llm-agent-supply.md` |
| 25 | 插件 / MCP / 模型供应链 | AI 扩展 | `techniques-llm-agent-supply.md` |
| 26 | RAG 与知识库越权检索 | AI 扩展 | `techniques-llm-data-privacy.md` |
| 27 | 训练 / 记忆 / 上下文泄露 | AI 扩展 | `techniques-llm-data-privacy.md` |
| 28 | 多租户隔离与模型资源滥用 | AI 扩展 | `techniques-llm-data-privacy.md`（资源滥用默认禁用） |
| 29 | 弱口令与默认凭据（WEB 应用 / 端口服务） | 补充 | `techniques-weak-credential.md`（凭据验证默认禁用） |
| 30 | 未授权访问与匿名可达（端口服务 / WEB 资源） | 补充 | `techniques-unauth-access.md`（只读判定） |

补充的 4 类依据：17 为 Web 最高频漏洞（原仅作前端候选面一笔带过）；18 对应 OWASP A02（加密失败）；19 对应 OWASP A09（日志与监控失败）；20 为注入类的独立高频面（LFI/RFI）。另在 `references/targets-domain-ip.md` 补充子域名接管与 DNS 配置核查，属目标适配强化、不计入漏洞类别编号。

补充的 2 类（29–30）依据：对应用户提出的「WEB 应用弱口令扫描、端口服务弱口令扫描 / 未授权访问探测」能力缺口；
29 对应 OWASP A07（身份识别与认证失败）中的弱口令 / 默认凭据面，30 对应 A01（访问控制失效）与 A05（安全配置错误）
中的匿名可达面。二者均为渗透 / 漏扫高频基础能力，故单列技术文档；实际凭据验证默认禁用，只读判定不落地执行命令
（详见各文档「硬红线」）。类别 2 的 URL 路径枚举与状态码判定属同轮强化，与 30 的认证要求判定分工、不重复执行。

AI 扩展 8 类（21–28）依据：对应 OWASP Top 10 for LLM Apps 相关条目——LLM01 提示注入（21、22、26 的间接注入面）、
LLM02 不安全输出处理（23）、LLM04 模型拒绝服务（28，默认禁用）、LLM05 供应链（25）、
LLM06 敏感信息泄露（27）、LLM07 不安全插件设计（25）、LLM08 过度代理（24）。

## 六、标准产出字段

所有技术产出统一包含以下最小字段（不适用项标「不适用」并说明），保证与数据契约一致：

`技术类型 / 目标资产标识 / 观察项（脱敏） / 判定要点或利用前提 / 初判严重性 / 证据编号 / 核实状态 / 授权强度`

- 初判严重性依 `references/common-evidence-rating.md`；证据编号依 `references/evidence-README.md`。
- 核实状态取「待核实 / 已核实 / 不启用」之一；未经所有者确认一律为「待核实」。
