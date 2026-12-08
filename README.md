# 信息系统安全评估 AI SKILLS

<img src="assets/security-assessment-avatar.png" alt="信息系统安全评估技能头像" width="120" />

本目录用于整理经授权的安全评估流程、辅助资料和交付成果。

## 安全与授权

- 仅评估书面授权明确涵盖的资产。
- 开始评估前，确认授权范围、时间窗口、允许使用的技术、速率限制和紧急联系人。
- 优先采用被动信息收集和非侵入式检查；仅使用组织批准的工具及配置。
- 不得对生产系统运行利用代码、发起凭据攻击、建立持久化或执行破坏性操作。
  任何需要利用漏洞进行的验证，都必须另行获得批准，并在隔离实验环境中由人工执行。
- **内部测试环境豁免**：内部系统、内网测试环境、本地开发或测试环境（不含真实生产数据 /
  真实用户数据、不外溢到生产或外部系统）免书面授权与登记，可用 L0/L1/L2 最大强度；
  证明即止、证据脱敏、不落地武器化载荷等操作底线仍适用。详见
  `security-assessment/references/common-authorization.md`。
- 如果活动涉及范围外资产、造成意外影响，或无法确认授权状态，请立即停止。
- 妥善保护收集到的数据，并按照约定的保留策略进行清理。

## 目录结构（WorkBuddy 开放平台技能包）

`security-assessment/` 是可直接上传 WorkBuddy 开放平台的**技能包**，遵循开放平台技能基础结构：

- `security-assessment/SKILL.md` — 技能定义与市场元数据，先选任务类型再选目标类型。
- `security-assessment/references/routing-matrix.md` — 任务 × 目标组合路由与强度上限。
- `security-assessment/references/tasks-*.md` — 任务流程：漏洞扫描 / 漏洞测试 / 渗透测试 / 代码审计 / 基线核查。
- `security-assessment/references/targets-*.md` — 目标适配：域名 IP / WEB / API / 移动 APP / AI 应用 / 小程序 / 云租户。
- `security-assessment/references/techniques-*.md` — 漏洞技术库（30 类按漏洞类型按需组合，含目录 / URL 资源探测、弱口令与默认凭据、未授权访问；DoS、模型资源滥用与凭据验证默认禁用，未授权访问仅只读判定）。
- `security-assessment/references/common-*.md` — 共用底座：授权、资产侦察、证据定级、验证边界、报告、整改。
- `security-assessment/references/config-scope.example.yaml` — 二维配置示例，使用仅供文档示例的地址。
- `security-assessment/references/evidence-README.md` — 证据目录使用说明。
- `security-assessment/references/tools-README.md` — 组织批准工具的集成说明。
- `security-assessment/scripts/` — 安全的管理辅助脚本说明；当前不包含扫描或漏洞利用自动化脚本。
- `security-assessment/templates/` — 授权范围、评估报告与严重性定级标准模板。
- `docs/` — 使用手册（见 `docs/usage-guide.md`），仓库级文档，不进入技能包。

## 触发词与调用方式

下表路径相对于 `security-assessment/` 目录。

### 任务类触发词

| 说法 | 路由到 |
|---|---|
| 漏洞扫描 / 漏扫 / 扫一遍 | `references/tasks-vulnerability-scanning.md` |
| 漏洞测试 / 按类型测一下 | `references/tasks-vulnerability-testing.md` |
| 渗透测试 / 渗透 / 全链路测试 | `references/tasks-penetration-testing.md` |
| 代码审计 / 白盒审计 / 源码审查 | `references/tasks-code-audit.md` |
| 基线核查 / 安全基线 / 配置核查 | `references/tasks-baseline-review.md` |

### 目标类触发词

| 说法 | 路由到 |
|---|---|
| 域名 / IP / 网段 / 子域 | `references/targets-domain-ip.md` |
| 网站 / WEB / 门户 / 系统 | `references/targets-web.md` |
| API / 接口 / OpenAPI | `references/targets-api.md` |
| APP / 安卓 / iOS / 客户端 | `references/targets-mobile.md` |
| AI 应用 / 大模型 / 智能体 / RAG | `references/targets-ai-app.md` |
| 小程序 / AppID | `references/targets-mini-program.md` |
| 云租户 / 云账号 / IAM | `references/targets-cloud.md` |

### 组合句式（推荐直接这样说）

- 「按 security-assessment 技能，对以下域名做一次漏洞扫描。」
- 「用漏洞测试流程，对这个 WEB API 按目标信号选测漏洞类型。」
- 「按渗透测试流程，对这组目标做六阶段测试，最后出攻击链报告。」
- 「对这份授权源码做代码审计，只出文件:行级候选清单。」
- 「对小程序包体做静态核查，后端接口按 API 授权范围处理。」

### 守门规则（路由器必须执行）

- 触发了任务或目标，但未取得 / 未提及书面授权 → 先停下，要求提供授权文件编号
  （对应 `security-assessment/templates/authorization-scope.md`），不得继续。
- 任务与目标只给出其一 → 只确认缺失的另一个维度，不启动。
- 出现 DoS / 模型资源滥用 / 弱口令爆破 / 凭据攻击 / 绕过授权验证等说法 → 直接拒绝并说明默认禁用规则；
  弱口令只保留策略与配置面核查，未授权访问只保留只读认证要求判定。

## 建议流程

完整的二维路由用法、阶段流程、与 AI 智能体的协作方式和新人上手路径，请参阅 `docs/usage-guide.md`。

1. 填写 `security-assessment/templates/authorization-scope.md` 并取得授权。
2. 在 `security-assessment/references/config-scope.example.yaml` 副本中选择任务类型与目标类型。
3. 按 `references/tasks-*.md` 对应流程执行，加载 `references/targets-*.md` 目标适配与 `references/techniques-*.md` 漏洞技术库。
4. 全程走 `references/common-*.md` 底座：授权 → 资产侦察 → 证据定级 → 验证边界 → 报告 → 整改。
5. 记录观察结果和证据，敏感数据控制在最小范围，并按授权要求安全处置。

本目录中的材料仅提供工作框架，不代表已获得测试任何系统的授权。
