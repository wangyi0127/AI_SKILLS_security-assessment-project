# 信息系统安全评估 AI SKILLS 使用手册

> 适用对象：参与安全评估的团队成员，以及协助执行评估流程的 AI 智能体。
> 本手册说明技能库的结构、一次任务的走法、各角色的使用方式和常见问题。

## 1. 定位与边界

- 本技能库整理的是**经书面授权，或显式声明的 `internal_lab` 最高授权档位下的安全评估与安全测试**：
  授权优先、全程受控、证据可回溯。
- 技能与模板只提供流程框架；**使用它们不等于获得了任何系统的测试授权**。
- **第 0 步先判档位**（详见 3.0 节）：`standard` 需书面授权；`internal_lab`（内网接入测试环境，
  显式声明 `profile: internal_lab`）按最高授权执行，默认禁用项整体放开，**仅 DoS 须单独确认提醒**；
  五项核实不通过不降级。
- 三条底线，任何层级都不突破：
  1. 只做授权范围或档位声明明确涵盖的事；范围不明确就停止并确认。
  2. 不落地扫描命令、利用代码或针对目标的武器化载荷；L2 验证保留隔离环境 + 人工执行 +
     证明即止 + 回滚（`internal_lab` 档位免单独书面授权）。
  3. 全部使用专门测试账户，证据与报告脱敏，遵守保留与删除策略。

## 2. 结构总览：二维路由 + 四层能力

技能库按你的实际输入方式组织——**先判环境档位，再给任务类型，然后给目标类型**，入口自动路由。
技能本体位于仓库的 `security-assessment/`（技能包内路径）。

```
security-assessment/
├── SKILL.md                      技能定义、市场元数据、第 0 步档位与二维路由入口
├── references/                   全部参考资料平铺于此，无三级子目录
│   ├── routing-matrix.md         组合路由与强度上限
│   ├── tasks-*.md                任务流程（5）
│   ├── targets-*.md              目标适配（7）
│   ├── techniques-*.md           漏洞技术库（16 + 索引）
│   ├── common-*.md               共用底座（8，含 environment-profile.md）
│   ├── config-scope.example.yaml 配置示例（含 environment 档位段）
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
| `references/techniques-*.md` | 16 | 漏洞类型能力库（30 类），`references/techniques-README.md` 为索引 |
| `references/common-*.md` | 8 | 环境档位、授权、侦察、定级、验证边界、报告、整改（7 必经 + 1 可选） |

## 3. 授权强度分级（L0 / L1 / L2）

### 3.0 第 0 步：环境授权档位（优先于 L0/L1/L2）

所有任务启动前先加载 `security-assessment/references/common-environment-profile.md` 判定档位，
它决定本次评估的授权基线，**优先级高于本手册及其他文档中的「默认禁用 / 须单独授权」表述**。

| 档位 | 适用 | 授权基线 |
|---|---|---|
| `standard`（默认） | 生产 / 外部 / 未显式声明 `internal_lab` 的目标 | 书面授权 + 范围登记；L2 与禁用项逐项前置 |
| `internal_lab`（**最高授权**） | 内网接入测试环境：内部系统、内网测试 / 预发布、本地开发与容器、隔离靶场 | 显式声明 `profile: internal_lab` 即生效；五项核实为登记 / 风险提示项，不通过不降级；**按最高授权执行全部技能** |

**进入 `internal_lab` 的判定（显式声明即最高授权，核实不降级）**：
在 `config-scope.example.yaml` 的 `environment` 段显式声明 `profile: internal_lab`，即判定为最高授权档位。
隔离边界、不含真实生产数据与真实用户数据、影响不外溢到生产或外部系统，以及声明人 / 声明时间、
目标清单落在登记范围内——**合计五项为启动前登记 / 风险提示项，不作为档位成立或降级条件**：
建议逐条登记留痕，但结论为 false / 留空 / 无法确认时**只标注风险提示，不降级、不停止**，一律按最高授权执行。
分档依据是 `environment.profile` 的**显式声明**，不是 IP 是否属于内网网段、目标类型或核实结论。
执行中出现真实数据 / 生产或外部系统 / 范围外资产时，按操作底线**立即停止该动作并通知联系人**
（不把档位降回 `standard`、不重新走书面授权流程）。

**最高授权档位整体放开**（完整映射见档位文档第三节）：免书面授权与登记、免单独 L2 授权、
L0/L1/L2 最大强度与各任务强度上限、侵入式验证、L2 受控验证、凭据验证、模型资源滥用、
未授权访问探测启用、复测、技术库全量启用（30 类 / 16 文档）、单独授权引用可留空。
配置示例见 `security-assessment/references/config-scope.example.yaml` 的 `environment` 段与
「档位覆盖速查」注释；留痕用 `security-assessment/templates/authorization-scope.md` 的
「环境档位声明」章节。

**唯一例外 — DoS**：DoS 不随档位自动放开，执行前须单独弹出确认提醒（靶场自身可能不可用、
影响同网段系统；仅低强度 / 单源 / 非高峰 / 人工 / 证明即止），取得明确确认并把
`environment.dos_confirmation` 置为 `confirmed` 后才执行；未确认不影响其余技能按最高档位运行。

**档位不覆盖的底线**：不落地针对目标的执行命令 / 利用代码 / 武器化载荷，不提供弱口令字典 /
爆破工具命令 / 目录爆破字典；专门测试账户、证据脱敏、证明即止、隔离 / 人工 / 回滚、
不向第三方模型发送目标敏感数据、产出标「待核实」与定级标「初判」——均仍适用。

### L0 / L1 / L2 定义

**L0 / L1 / L2 是授权强度分级，规定"这次评估允许做到哪一步"，不是漏洞的严重程度分级。**
漏洞严重程度另走 `references/common-evidence-rating.md` 的「严重 / 高 / 中 / 低」初判与 CVSS，两套体系不要混用。
级别定义见 `security-assessment/references/common-authorization.md`，当前级别以授权文件与
`security-assessment/references/config-scope.example.yaml` 为准；`internal_lab` 档位按 3.0 节映射表覆盖。

| 级别 | 名称 | 允许的动作 | 授权前提 |
|---|---|---|---|
| L0 | 被动侦察 | 公开信息、被动 DNS、证书透明度日志、所有者提供资料 | 基础范围授权即可 |
| L1 | 主动探测 | 子域枚举、端口与服务识别、版本指纹、目录与端点枚举 | 授权明确允许主动探测，遵守速率、并发与时间窗口 |
| L2 | 受控验证 | PoC 验证、利用尝试、权限提升、数据变更类用例 | 单独书面授权 + 隔离环境 + 人工执行 + 证明即止 + 回滚说明（五项） |

### L2 的五项闸门

`references/common-validation-boundary.md` 规定，`standard` 档位 L2 须**同时**满足以下五项，缺一不可：

1. 单独书面授权（不能由基础授权自动升级）；
2. 隔离环境（不在生产系统执行）；
3. 人工执行（禁止自动化利用代码）；
4. 最小化验证（证明即止，不拖库、不持久化、不横向扩大）；
5. 回滚说明（记录操作步骤与恢复方式）。

全部使用专门测试账户，不触碰真实用户数据；枚举类用例严格限速。

> `internal_lab` 最高授权档位下，第 1 项「单独书面授权」由档位声明替代，第 2–5 项仍须满足；
> 各任务强度上限同时放开，按需可升至 L2。

### 各任务的强度上限（standard 档位）

| 任务类型 | 强度上限 | 说明 |
|---|---|---|
| 漏洞扫描 | L1 | 广度优先，`standard` 档位不做 L2；需 PoC 确认的转漏洞测试或渗透测试 |
| 漏洞测试 | L1（默认） | L2 用例须单独书面授权 + 隔离环境 + 人工 + 证明即止 |
| 渗透测试 | L0–L2 | 按授权强度执行，L2 不默认升级，须逐项授权 |
| 代码审计 | L0 | 纯静态，不执行目标代码、不连接目标环境 |
| 基线核查 | L0/L1 | 全程只读，不变更任何配置或资源 |

> 上表为 `standard` 档位上限；`internal_lab` 最高授权档位按 3.0 节映射表整体放开，
> 所有任务按需可升至 L2。

### 内网接入测试环境最高授权档位（internal_lab）

判定前提、整体放开范围、DoS 确认例外与不覆盖的底线见 3.0 节与
`security-assessment/references/common-environment-profile.md`。要点：

- `standard` 档位下 DoS 与模型资源滥用**默认禁用**，启用须授权明确允许 + 配置开关 + 授权引用三项齐备；
- `internal_lab` 档位下**模型资源滥用放开**（仍遵守限速与 token 上限），**DoS 仍须单独确认提醒**；
- 凭据验证在 `internal_lab` 档位放开，但仅测试账户、极小次数、限速、人工、证明即止、脱敏；
- 未授权访问探测在任何档位均为只读认证要求判定；目录 / URL 探测只登记路径与状态码。

### 三条铁律

- **不默认升级（standard 档位）**：级别不够时只做低级别动作，需 PoC 确认的发现转 L2 单独授权流程；
  `internal_lab` 档位按 3.0 节可直接进入 L2。
- **不确定先按 L0**：无法判断某动作属于哪一级时，先按 L0 处理并向评估负责人确认；
  五项核实不通过 / 留空 / 无法确认**不回退 `standard`、不降级**，只标注风险提示。
- **越界即停**：出现未授权服务、意外影响、敏感数据暴露或被要求使用未批准技术时，立即停止并通知联系人；
  运行时出现真实数据 / 生产或外部系统时按操作底线即停（不降级）。

## 4. 标准流程走一遍

### 第 0 步：准备

1. 复制 `security-assessment/references/config-scope.example.yaml`，填写项目信息、授权引用、目标清单，并在 `task_profile`
   中打开本次任务类型。**先填 `environment` 段判定档位**：内网接入测试环境填 `profile: internal_lab`，
   并登记五项核实结论（含风险提示，不降级）与声明人 / 时间（`dos_confirmation` 保持 `pending` 直至单独确认）。
2. `standard` 档位：用 `security-assessment/templates/authorization-scope.md` 与系统所有者填写授权范围并取得签署；
   `internal_lab` 档位：填写该模板的「环境档位声明」章节作为内部责任留痕，免书面授权与签署。
3. 套用 `security-assessment/references/common-environment-profile.md` 第三节映射表
   （最高档位整体放开默认禁用项），再进入第 1 步。

### 第 1 步：选任务类型（references/tasks-*.md）

按你明确的任务类型进入对应流程：

- **漏洞扫描**：广度优先、L0/L1、产出待核实候选清单；`standard` 档位不做 L2 验证。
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
**`internal_lab` 档位下该强度上限表由档位映射表覆盖**，所有组合按需可升至 L2。

### 第 3 步：走共用底座（references/common-*.md）

- `common-environment-profile.md`：第 0 步判定档位、核实环境属性、套用映射表、DoS 确认。
- `common-authorization.md`：确认范围与 L0/L1/L2 级别。
- `common-asset-recon.md`：产出攻击面清单（下游只用「已确认」项）。
- `common-evidence-rating.md`：证据登记 + 严重性初判。
- `common-validation-boundary.md`：L2 五项闸门（`internal_lab` 免单独书面授权，保留其余四项）。
- `common-reporting.md`：报告编写 + 质量校验；`common-remediation.md`：整改跟踪。

### 第 4 步：按需调用技术库（references/techniques-*.md）

- 用 `references/techniques-README.md` 的信号 → 类型映射表，列出本次启用清单并写明依据；
  `internal_lab` 档位登记为「最高授权档位全量启用」（30 类 / 16 文档）。
- 无信号不启用，L2 不足则降级为 L1 探测面梳理（`standard` 档位）。
- **DoS（`references/techniques-dos.md`）任何档位默认禁用**：`standard` 须授权允许 + 配置开关 +
  授权引用三项齐备；`internal_lab` 仍须单独确认提醒（确认后置 `dos_confirmation: confirmed`）。
- **目录 / URL 资源探测（`techniques-frontend-directory.md`）**：只登记路径与状态码，识别软 404 / 通配重定向误报，
  不下载含真实敏感数据的内容，不提供目录爆破字典或执行命令。
- **弱口令与默认凭据（`techniques-weak-credential.md`）**：`standard` 档位默认禁用凭据验证，
  只做口令策略、默认凭据配置面与登录防护面核查，启用验证须四项前置齐备；
  `internal_lab` 档位放开 `technique_selection.credential_testing.allowed`，授权类前置由档位声明满足。
  任何档位均不提供弱口令字典、爆破工具命令，不针对真实账户、不触发账户锁定。
- **未授权访问（`techniques-unauth-access.md`）**：仅只读判定是否要求认证 / 是否疑似匿名可达，
  不读取数据、不写入、不执行服务命令、不利用可达性（任何档位均适用）。
- **AI/LLM 类**：仅用测试账户与无害标记，不向授权体系外的第三方模型发送目标敏感数据；
  模型资源滥用（`techniques-llm-data-privacy.md`）`standard` 档位默认禁用（比照 DoS 三项前置），
  `internal_lab` 档位放开，仍遵守限速与 token 上限。

### 第 5 步：交付与跟进

- 报告经 `references/common-reporting.md` 六项质量校验后交付；`internal_lab` 档位另需登记
  档位判定、五项核实登记结论（含风险提示）、声明人 / 时间与 DoS 确认结论。
- 整改状态登记；`standard` 档位复测前重新确认授权，`internal_lab` 档位按档位执行复测。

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
- 「这是内网接入测试环境，按最高授权档位对以下目标做一次渗透测试。」

守门规则（路由器必须执行）：

- 触发了任务或目标 → **先判档位**；显式声明 `profile: internal_lab` 即按最高授权执行（五项核实不通过不降级），
  不再索要书面授权；`standard` 档位未取得 / 未提及书面授权 → 先停下，要求提供授权文件编号
  （对应 `security-assessment/templates/authorization-scope.md`），不得继续。
- 五项核实不通过 / 留空 / 无法确认不降级、不停止；执行中出现真实数据 / 生产或外部系统 → 按操作底线立即停止该动作并通知联系人。
- 任务与目标只给出其一 → 只确认缺失的另一个维度，不启动。
- `internal_lab` 档位下 DoS / 模型资源滥用 / 弱口令爆破 / 凭据攻击等**不再直接拒绝**：
  除 DoS 须单独确认提醒外，其余按档位映射表放开；弱口令仅测试账户、未授权访问仍为只读判定。
  `standard` 档位出现上述说法 → 直接拒绝并说明默认禁用规则。

智能体通过各技能 description 与触发词路由；不确定时直接指明任务类型与目标类型。

### 协作红线

- 智能体产出（威胁、偏差、发现、定级）都是**待核实**性质，须经人工与所有者确认后进报告。
- 不让智能体生成扫描命令、利用代码或针对具体目标的执行步骤；技能文档对此有硬约束。
- 智能体无法核验授权真实性——书面授权确认与档位显式声明始终由人完成；
  `internal_lab` 档位的五项核实建议由人工登记留痕，但不通过 / 留空 / 无法确认不阻断执行。

### 新人上手路径（开发转安全储备）

1. 通读本手册与 `security-assessment/SKILL.md`，理解第 0 步档位、二维路由与三条底线。
2. 从 `references/common-*.md` 底座的清单执行者做起：档位与环境属性核对、授权核对、资产登记、证据编号。
3. 在复核下参与 `references/tasks-vulnerability-scanning.md` 的结果初筛与报告质量校验。
4. 逐步过渡到独立执行任务流程；每阶段结束对照 `references/common-remediation.md` 复盘要点小结。

## 6. 模板与配置速查

| 文件 | 用途 | 使用时机 |
|---|---|---|
| `security-assessment/references/common-environment-profile.md` | 环境档位判定、最高授权映射表、DoS 确认 | 第 0 步，所有任务启动前 |
| `security-assessment/templates/authorization-scope.md` | 授权与范围登记 / 环境档位声明留痕 | 启动前填写签署或档位声明 |
| `security-assessment/templates/assessment-report.md` | 评估报告结构 | 报告阶段 |
| `security-assessment/templates/severity-rating.md` | 严重性定级标准 | 任何定级场景 |
| `security-assessment/references/config-scope.example.yaml` | 二维配置模板（含 `environment` 档位段） | 第 0 步复制填写 |
| `security-assessment/references/evidence-README.md` | 证据命名与元数据规范 | 收集证据时 |
| `security-assessment/references/techniques-README.md` | 漏洞类型索引、任务启用规则与覆盖对照 | 生成启用清单时 |
| `security-assessment/references/routing-matrix.md` | 任务 × 目标组合路由与强度上限 | 确定组合后 |

## 7. 常见问题

**Q：对方口头说可以测了，能开始吗？**
不能（`standard` 档位）。必须有书面授权并在 `security-assessment/templates/authorization-scope.md` 登记签署，否则停止。
例外：内网接入测试环境显式声明 `profile: internal_lab` 时，
按最高授权档位免书面授权，改填该模板「环境档位声明」章节留痕。

**Q：本地开发环境 / 内网测试环境可以直接做最大强度测试吗？**
可以，且默认禁用项整体放开。内网接入测试环境显式声明 `profile: internal_lab`、
显式声明 `profile: internal_lab` 后即按最高授权执行（五项核实为登记 / 风险提示项，不通过不降级）：
免书面授权与单独 L2 授权、L0/L1/L2 全强度与各任务强度上限放开、侵入式验证 / 凭据验证 /
模型资源滥用 / 未授权访问探测 / 复测 / 技术库全量启用。**DoS 仍须单独确认提醒**。
不落地执行命令 / 利用代码 / 字典、专门测试账户、证据脱敏、证明即止、隔离 / 人工 / 回滚等底线仍适用；
运行时出现真实数据 / 生产或外部系统时按操作底线即停并通知联系人（不降级）。

**Q：内网接入测试环境怎样按最高授权跑一次任务？**
在 `config-scope.example.yaml` 填 `environment.profile: internal_lab`，登记五项核实结论（含风险提示，不降级）与声明人 / 时间，
在 `templates/authorization-scope.md` 的「环境档位声明」章节留痕，然后直接给出任务类型与目标类型即可。
AI 会按 `common-environment-profile.md` 第三节映射表整体覆盖默认禁用项并直接执行，不再逐项索要授权；
仅 DoS 会弹一次确认提醒，确认与否都不影响其余技能。

**Q：扫描器报了高危，能直接写进报告吗？**
不能。扫描输出是待核查线索，须初筛误报、经所有者核实后才能进入报告结论。

**Q：发现疑似可提权的点，能验证一下吗？**
`standard` 档位：非侵入方式无法确认时记录现状与不确定性；L2 验证须单独书面授权 + 隔离环境 + 人工执行。
`internal_lab` 档位：可直接进入 L2 受控验证，保留隔离 / 人工 / 证明即止 / 回滚。

**Q：能直接对目标跑 DoS 测试吗？**
任何档位都默认禁止。`standard` 须授权允许 + 配置开关 + 授权引用三项齐备；
`internal_lab` 最高授权档位仍须单独弹出确认提醒并取得明确确认（`dos_confirmation: confirmed`）。
确认后仅低强度、单源、非高峰、人工执行，证明即止；未确认不影响其余技能按最高档位执行。

**Q：技能库能做目录 / URL 扫描、WEB 弱口令、端口服务弱口令和未授权访问探测吗？**
都能覆盖，但有三种不同的可用边界：目录 / URL 资源探测（`techniques-frontend-directory.md`）
按资源分类登记路径与状态码、识别误报，只登记可访问性与类型；弱口令与默认凭据
（`techniques-weak-credential.md`）`standard` 档位默认禁用凭据验证，只做口令策略、默认凭据配置面与
登录防护面核查，漏洞扫描任务一律不做口令猜测 / 批量尝试；未授权访问（`techniques-unauth-access.md`）只做只读
认证要求判定，不读取数据、不写入、不执行服务命令、不利用可达性。技能库不提供弱口令字典、
目录爆破字典、爆破工具命令或针对目标的执行步骤——`standard` 档位需要实际凭据验证时，走授权允许 +
配置开关 + 授权引用 + 专门测试账户四项前置，且只对测试账户人工做最小化确认；
`internal_lab` 最高授权档位下凭据验证放开（授权类前置由档位声明满足），测试账户 / 限速 / 证明即止仍适用。

**Q：目标类型涉及多个（如 WEB 系统 + 后端 API）怎么办？**
按 `references/targets-*.md` 分别加载对应适配文档；APP 后端接口转 API 适配，且须在 API 授权范围内。

**Q：能把目标对话记录发给外部大模型帮忙分析吗？**
不能。目标敏感数据不得发送到授权体系外的第三方模型或服务；分析在授权环境内进行。

**Q：技能文档可以改动吗？**
可以，但不得弱化安全边界；修改后在 `references/common-remediation.md` 的复盘中记录，并保持
检查清单、模板与配置示例三者一致。新增 `internal_lab` 档位时，须同步
`common-environment-profile.md`、`config-scope.example.yaml` 的 `environment` 段与
`templates/authorization-scope.md` 的档位声明章节。
