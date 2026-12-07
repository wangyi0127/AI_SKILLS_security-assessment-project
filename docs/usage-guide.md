# 信息系统安全评估 AI SKILLS 使用手册

> 适用对象：参与安全评估的团队成员，以及协助执行评估流程的 AI 智能体。
> 本手册说明技能库的结构、一次任务的走法、各角色的使用方式和常见问题。

## 1. 定位与边界

- 本技能库整理的是**经书面授权的安全评估与安全测试**：授权优先、全程受控、证据可回溯。
- 技能与模板只提供流程框架；**使用它们不等于获得了任何系统的测试授权**。
- 三条底线，任何层级都不突破：
  1. 只做授权文件明确涵盖的事；范围不明确就停止并确认。
     **例外**：内部系统 / 内网测试环境 / 本地开发或测试环境命中豁免，免书面授权，
     可用 L0/L1/L2 最大强度（详见第 3 节）。
  2. 不落地扫描命令、利用代码或针对目标的武器化载荷；L2 验证须单独授权 + 隔离环境 + 人工执行
     （豁免环境免单独授权，保留隔离与证明即止）。
  3. 全部使用专门测试账户，证据与报告脱敏，遵守保留与删除策略。

## 2. 结构总览：二维路由 + 四层能力

技能库按你的实际输入方式组织——**先给任务类型，再给目标类型**，入口自动路由。
技能本体位于仓库的 `security-assessment/`（技能包内路径）。

```
security-assessment/
├── SKILL.md                      技能定义、市场元数据与二维路由入口
├── references/                   全部参考资料平铺于此，无三级子目录
│   ├── routing-matrix.md         组合路由与强度上限
│   ├── tasks-*.md                任务流程（5）
│   ├── targets-*.md              目标适配（7）
│   ├── techniques-*.md           漏洞技术库（14 + 索引）
│   ├── common-*.md               共用底座（7）
│   ├── config-scope.example.yaml 配置示例
│   ├── evidence-README.md        证据目录说明
│   └── tools-README.md           工具集成说明
├── scripts/README.md             管理辅助脚本说明
└── templates/*.md                授权、报告与定级模板
```

> 开放平台仅支持「根目录 / 二级目录 / 文件」三层结构，因此所有参考资料均平铺在 `references/` 下，用文件名前缀区分能力域。

| 层 | 文件数 | 作用 |
|---|---|---|
| `references/routing-matrix.md` | 1 | 任务 × 目标组合的加载文档、强度上限与产出重点 |
| `references/tasks-*.md` | 5 | 对应你给的任务类型，决定流程深度与产出 |
| `references/targets-*.md` | 7 | 对应你给的目标类型，规定该类目标的用例域与边界 |
| `references/techniques-*.md` | 14 | 漏洞类型能力库（28 类），`references/techniques-README.md` 为索引 |
| `references/common-*.md` | 7 | 授权、侦察、定级、验证边界、报告、整改（6 必经 + 1 可选） |

## 3. 授权强度分级（L0 / L1 / L2）

**L0 / L1 / L2 是授权强度分级，规定"这次评估允许做到哪一步"，不是漏洞的严重程度分级。**
漏洞严重程度另走 `references/common-evidence-rating.md` 的「严重 / 高 / 中 / 低」初判与 CVSS，两套体系不要混用。
级别定义见 `security-assessment/references/common-authorization.md`，当前级别以授权文件与
`security-assessment/references/config-scope.example.yaml` 为准。

| 级别 | 名称 | 允许的动作 | 授权前提 |
|---|---|---|---|
| L0 | 被动侦察 | 公开信息、被动 DNS、证书透明度日志、所有者提供资料 | 基础范围授权即可 |
| L1 | 主动探测 | 子域枚举、端口与服务识别、版本指纹、目录与端点枚举 | 授权明确允许主动探测，遵守速率、并发与时间窗口 |
| L2 | 受控验证 | PoC 验证、利用尝试、权限提升、数据变更类用例 | 单独书面授权 + 隔离环境 + 人工执行 + 证明即止 |

### L2 的五项闸门

`references/common-validation-boundary.md` 规定，L2 须**同时**满足以下五项，缺一不可：

1. 单独书面授权（不能由基础授权自动升级）；
2. 隔离环境（不在生产系统执行）；
3. 人工执行（禁止自动化利用代码）；
4. 最小化验证（证明即止，不拖库、不持久化、不横向扩大）；
5. 回滚说明（记录操作步骤与恢复方式）。

全部使用专门测试账户，不触碰真实用户数据；枚举类用例严格限速。

### 各任务的强度上限

| 任务类型 | 强度上限 | 说明 |
|---|---|---|
| 漏洞扫描 | L1 | 广度优先，任何情况下不做 L2；需 PoC 确认的转漏洞测试或渗透测试 |
| 漏洞测试 | L1（默认） | L2 用例须单独书面授权 + 隔离环境 + 人工 + 证明即止 |
| 渗透测试 | L0–L2 | 按授权强度执行，L2 不默认升级，须逐项授权 |
| 代码审计 | L0 | 纯静态，不执行目标代码、不连接目标环境 |
| 基线核查 | L0/L1 | 全程只读，不变更任何配置或资源 |

DoS 与模型资源滥用在所有任务中**默认禁用**，不因任务或目标类型改变；启用须授权明确允许 + 配置开关 + 授权引用三项齐备。

### 内部测试环境豁免（免书面授权）

符合以下全部条件的环境，**免书面授权文件与登记流程**，可直接按最大强度（L0/L1/L2 全开，
含 PoC 验证、利用尝试、权限提升、数据变更类用例）执行，不受上表强度上限约束：

- 内部系统 / 内网测试环境 / 本地开发或测试环境（本机 localhost、本地容器、测试桩、内网测试 / 预发布环境）；
- 不含真实生产数据与真实用户数据，使用专门测试账户；
- 影响仅限该测试环境，不外溢到生产系统或外部网络。

豁免只免除审批与登记环节，以下操作底线仍适用：证明即止（不拖库、不持久化、不横向扩大）、
隔离环境、人工执行、回滚说明、证据脱敏、不落地武器化载荷。
一旦涉及生产数据 / 真实用户数据 / 生产环境 / 外部系统，立即退出豁免回到书面授权流程；
环境属性无法确认时按非豁免处理。DoS 与模型资源滥用不因环境豁免而自动启用。

### 三条铁律

- **不默认升级**：级别不够时只做低级别动作，需 PoC 确认的发现转 L2 单独授权流程。
- **不确定先按 L0**：无法判断某动作属于哪一级时，先按 L0 处理并向评估负责人确认。
- **越界即停**：出现未授权服务、意外影响、敏感数据暴露或被要求使用未批准技术时，立即停止并通知联系人。

## 4. 标准流程走一遍

### 第 0 步：准备

1. 复制 `security-assessment/references/config-scope.example.yaml`，填写项目信息、授权引用、目标清单，并在 `task_profile`
   中打开本次任务类型。
2. 用 `security-assessment/templates/authorization-scope.md` 与系统所有者填写授权范围并取得签署。

### 第 1 步：选任务类型（references/tasks-*.md）

按你明确的任务类型进入对应流程：

- **漏洞扫描**：广度优先、L0/L1、产出待核实候选清单；不做 L2 验证。
- **漏洞测试**：按目标信号从 `references/techniques-*.md` 选类型逐项核查，L1 为主。
- **渗透测试**：六阶段全链路（授权→侦察→威胁建模→漏洞分析→受控验证→报告）。
- **代码审计**：仅 L0 静态，基于授权源码与 SAST 报告产出文件:行级候选缺陷清单。
- **基线核查**：L0/L1 只读，对照基线标准产出偏差清单，不变更任何配置或资源。

### 第 2 步：选目标类型（references/targets-*.md）

按目标类型加载适配文档，逐项做范围校验（相邻资产不纳入、第三方托管确认许可、
APP 后端接口须在 API 授权内）。
任务与目标的组合落点查 `security-assessment/references/routing-matrix.md`：它明确每个组合加载哪些文档、
强度上限（扫描 ≤ L1 / 测试 L1 / 渗透 L0–L2 / 代码审计 L0 / 基线核查 L0–L1）与产出重点；
新增目标（AI 应用、小程序、云租户）的组合见该文件「扩展组合总表」。

### 第 3 步：走共用底座（references/common-*.md）

- `authorization.md`：确认范围与 L0/L1/L2 级别。
- `asset-recon.md`：产出攻击面清单（下游只用「已确认」项）。
- `evidence-rating.md`：证据登记 + 严重性初判。
- `validation-boundary.md`：L2 单独授权 + 隔离环境 + 证明即止。
- `reporting.md`：报告编写 + 质量校验；`remediation.md`：整改跟踪。

### 第 4 步：按需调用技术库（references/techniques-*.md）

- 用 `references/techniques-README.md` 的信号 → 类型映射表，列出本次启用清单并写明依据。
- 无信号不启用，L2 不足则降级为 L1 探测面梳理。
- **DoS（`references/techniques-dos.md`）默认禁用**：授权明确允许 + 配置开关 + 授权引用三项齐备才可低强度验证。
- **AI/LLM 类**：仅用测试账户与无害标记，不向授权体系外的第三方模型发送目标敏感数据；
  模型资源滥用（`llm-data-privacy.md`）同默认禁用，比照 DoS 三项前置。

### 第 5 步：交付与跟进

- 报告经 `references/common-reporting.md` 六项质量校验后交付。
- 整改状态登记；复测前重新确认授权（新的评估活动）。

## 5. 与 AI 智能体协作

### 触发词与调用方式

任务类触发词（与项目 `README.md` 一致）：

| 说法 | 路由到 |
|---|---|
| 漏洞扫描 / 漏扫 / 扫一遍 | references/tasks-vulnerability-scanning.md |
| 漏洞测试 / 按类型测一下 | references/tasks-vulnerability-testing.md |
| 渗透测试 / 渗透 / 全链路测试 | references/tasks-penetration-testing.md |
| 代码审计 / 白盒审计 / 源码审查 | references/tasks-code-audit.md |
| 基线核查 / 安全基线 / 配置核查 | references/tasks-baseline-review.md |

目标类触发词：

| 说法 | 路由到 |
|---|---|
| 域名 / IP / 网段 / 子域 | references/targets-domain-ip.md |
| 网站 / WEB / 门户 / 系统 | references/targets-web.md |
| API / 接口 / OpenAPI | references/targets-api.md |
| APP / 安卓 / iOS / 客户端 | references/targets-mobile.md |
| AI 应用 / 大模型 / 智能体 / RAG | references/targets-ai-app.md |
| 小程序 / AppID | references/targets-mini-program.md |
| 云租户 / 云账号 / IAM | references/targets-cloud.md |

组合句式（推荐直接这样说）：

- 「按 security-assessment 技能，对以下域名做一次漏洞扫描。」
- 「用漏洞测试流程，对这个 WEB API 按目标信号选测漏洞类型。」
- 「按渗透测试流程，对这组目标做六阶段测试，最后出攻击链报告。」
- 「对这份授权源码做代码审计，只出文件:行级候选清单。」
- 「对小程序包体做静态核查，后端接口按 API 授权范围处理。」

守门规则（路由器必须执行）：

- 触发了任务或目标，但未取得 / 未提及书面授权 → 先停下，要求提供授权文件编号
  （对应 `security-assessment/templates/authorization-scope.md`），不得继续。
- 任务与目标只给出其一 → 只确认缺失的另一个维度，不启动。
- 出现 DoS / 模型资源滥用 / 绕过授权验证等说法 → 直接拒绝并说明默认禁用规则。

智能体通过各技能 description 与触发词路由；不确定时直接指明任务类型与目标类型。

### 协作红线

- 智能体产出（威胁、偏差、发现、定级）都是**待核实**性质，须经人工与所有者确认后进报告。
- 不让智能体生成扫描命令、利用代码或针对具体目标的执行步骤；技能文档对此有硬约束。
- 智能体无法核验授权真实性——授权确认始终由人完成。

### 新人上手路径（开发转安全储备）

1. 通读本手册与 `security-assessment/SKILL.md`，理解二维路由与三条底线。
2. 从 `references/common-*.md` 底座的清单执行者做起：授权核对、资产登记、证据编号。
3. 在复核下参与 `references/tasks-vulnerability-scanning.md` 的结果初筛与报告质量校验。
4. 逐步过渡到独立执行任务流程；每阶段结束对照 `references/common-remediation.md` 复盘要点小结。

## 6. 模板与配置速查

| 文件 | 用途 | 使用时机 |
|---|---|---|
| `security-assessment/templates/authorization-scope.md` | 授权与范围登记 | 启动前填写签署 |
| `security-assessment/templates/assessment-report.md` | 评估报告结构 | 报告阶段 |
| `security-assessment/templates/severity-rating.md` | 严重性定级标准 | 任何定级场景 |
| `security-assessment/references/config-scope.example.yaml` | 二维配置模板 | 第 0 步复制填写 |
| `security-assessment/references/evidence-README.md` | 证据命名与元数据规范 | 收集证据时 |
| `security-assessment/references/techniques-README.md` | 漏洞类型索引、任务启用规则与覆盖对照 | 生成启用清单时 |
| `security-assessment/references/routing-matrix.md` | 任务 × 目标组合路由与强度上限 | 确定组合后 |

## 7. 常见问题

**Q：对方口头说可以测了，能开始吗？**
不能。必须有书面授权并在 `security-assessment/templates/authorization-scope.md` 登记签署，否则停止。
例外：内部系统 / 内网测试环境 / 本地开发或测试环境命中豁免时免书面授权，但须确认不含真实数据。

**Q：本地开发环境 / 内网测试环境可以直接做最大强度测试吗？**
可以。内部系统 / 内网测试环境 / 本地开发或测试环境，在不含真实生产数据、不外溢到生产或外部系统的
前提下命中豁免，免书面授权与登记，可用 L0/L1/L2 最大强度（含 L2 受控验证）。
但证明即止、不拖库、不持久化、不落地武器化载荷等操作底线仍适用；DoS 与模型资源滥用不自动启用。

**Q：扫描器报了高危，能直接写进报告吗？**
不能。扫描输出是待核查线索，须初筛误报、经所有者核实后才能进入报告结论。

**Q：发现疑似可提权的点，能验证一下吗？**
非侵入方式无法确认时记录现状与不确定性；L2 验证须单独书面授权 + 隔离环境 + 人工执行。

**Q：能直接对目标跑 DoS 测试吗？**
默认禁止。DoS 类须授权明确允许 + 配置开关 + 授权引用三项齐备，且仅低强度、单源、
非高峰、人工执行，证明即止。

**Q：目标类型涉及多个（如 WEB 系统 + 后端 API）怎么办？**
按 `references/targets-*.md` 分别加载对应适配文档；APP 后端接口转 API 适配，且须在 API 授权范围内。

**Q：能把目标对话记录发给外部大模型帮忙分析吗？**
不能。目标敏感数据不得发送到授权体系外的第三方模型或服务；分析在授权环境内进行。

**Q：技能文档可以改动吗？**
可以，但不得弱化安全边界；修改后在 `references/common-remediation.md` 的复盘中记录，并保持
检查清单、模板与配置示例三者一致。
