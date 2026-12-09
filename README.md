# 信息系统安全评估 AI SKILLS

<img src="assets/security-assessment-avatar.png" alt="信息系统安全评估技能头像" width="120" />

本目录用于整理经授权，或经核实的内网接入测试环境最高授权档位下的安全评估流程、辅助资料和交付成果。

> **项目仓库**：https://github.com/wangyi0127/security-assessment-skills
> 克隆命令：`git clone https://github.com/wangyi0127/security-assessment-skills.git`

## 安全与授权

- **第 0 步先判环境授权档位**：`standard`（默认）仅评估书面授权明确涵盖的资产；
  `internal_lab`（内网接入测试环境）按最高授权执行。
- `standard` 档位：开始评估前，确认授权范围、时间窗口、允许使用的技术、速率限制和紧急联系人；
  优先采用被动信息收集和非侵入式检查；仅使用组织批准的工具及配置。
- 不得对生产系统运行利用代码、发起凭据攻击、建立持久化或执行破坏性操作。
  任何需要利用漏洞进行的验证，在 `standard` 档位都必须另行获得批准，并在隔离实验环境中由人工执行。
- **内网接入测试环境最高授权档位（`internal_lab`）**：内部系统、内网测试 / 预发布环境、
  本地开发与容器、隔离靶场，在配置 `environment` 段**显式声明 `profile: internal_lab` 后，
  即按最高授权执行全部技能**：免书面授权与登记、免单独 L2 授权、
  L0/L1/L2 最大强度与各任务强度上限放开、侵入式验证 / 凭据验证 / 模型资源滥用 /
  未授权访问探测 / 复测 / 技术库全量启用等默认禁用项整体放开。
  **DoS 仍须单独确认提醒**（见 `security-assessment/references/techniques-dos.md`）。
  三项环境属性（隔离边界 / 不含真实数据 / 不外溢生产或外部）与声明人 / 时间、范围登记合计五项为
  **登记 / 风险提示项**，不通过 / 留空 / 无法确认只标注提示，**不降级、不停止**。
- **档位不覆盖的操作底线**：不落地针对目标的执行命令 / 利用代码 / 武器化载荷，不提供弱口令字典 /
  爆破工具命令 / 目录爆破字典；专门测试账户、证据脱敏、证明即止、隔离 / 人工 / 回滚、
  不向第三方模型发送目标敏感数据、产出标「待核实」与定级标「初判」——任何档位均适用。
- 五项核实不通过 / 留空 / 无法确认**不降级、不停止**（只标注风险提示）；
  执行中出现真实数据 / 生产或外部系统 / 范围外资产时，按操作底线立即停止该动作并通知联系人
  （不把档位降回 `standard`、不重新走书面授权流程）。
- 妥善保护收集到的数据，并按照约定的保留策略进行清理。

详见 `security-assessment/references/common-environment-profile.md`（档位唯一入口）、
`security-assessment/references/common-authorization.md` 与 `docs/usage-guide.md` 第 3.0 节。

## 目录结构（WorkBuddy 开放平台技能包）

`security-assessment/` 是可直接上传 WorkBuddy 开放平台的**技能包**，遵循开放平台技能基础结构：

- `security-assessment/SKILL.md` — 技能定义与市场元数据，第 0 步判环境档位，再选任务类型与目标类型。
- `security-assessment/references/common-environment-profile.md` — 环境分级与授权档位（第 0 步，最高授权映射表、DoS 确认）。
- `security-assessment/references/routing-matrix.md` — 任务 × 目标组合路由与强度上限。
- `security-assessment/references/tasks-*.md` — 任务流程：漏洞扫描 / 漏洞测试 / 渗透测试 / 代码审计 / 基线核查。
- `security-assessment/references/targets-*.md` — 目标适配：域名 IP / WEB / API / 移动 APP / AI 应用 / 小程序 / 云租户。
- `security-assessment/references/techniques-*.md` — 漏洞技术库（30 类按漏洞类型按需组合，含目录 / URL 资源探测、弱口令与默认凭据、未授权访问；DoS / 模型资源滥用 / 凭据验证在 `standard` 档位默认禁用，`internal_lab` 档位整体放开，未授权访问任何档位仅只读判定）。
- `security-assessment/references/common-*.md` — 共用底座（8）：环境档位、授权、资产侦察、证据定级、验证边界、报告、整改、威胁建模（可选）。
- `security-assessment/references/config-scope.example.yaml` — 二维配置示例，含 `environment` 档位段与「档位覆盖速查」注释。
- `security-assessment/references/evidence-README.md` — 证据目录使用说明。
- `security-assessment/references/tools-README.md` — 组织批准工具的集成说明。
- `security-assessment/scripts/` — 安全的管理辅助脚本说明；当前不包含扫描或漏洞利用自动化脚本。
- `security-assessment/templates/` — 授权范围（含「环境档位声明」章节）、评估报告与严重性定级标准模板。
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
- 「这是内网接入测试环境，按最高授权档位对以下目标做一次渗透测试。」

### 守门规则（路由器必须执行）

- 触发了任务或目标 → **先判档位**；显式声明 `profile: internal_lab` 即按最高授权执行（五项核实不通过不降级），
  不再索要书面授权；`standard` 档位未取得 / 未提及书面授权 → 先停下，要求提供授权文件编号
  （对应 `security-assessment/templates/authorization-scope.md`），不得继续。
- 五项核实不通过 / 留空 / 无法确认不降级、不停止；执行中出现真实数据 / 生产或外部系统 → 按操作底线立即停止该动作并通知联系人。
- 任务与目标只给出其一 → 只确认缺失的另一个维度，不启动。
- `standard` 档位出现 DoS / 模型资源滥用 / 弱口令爆破 / 凭据攻击 / 绕过授权验证等说法 →
  直接拒绝并说明默认禁用规则；弱口令只保留策略与配置面核查，未授权访问只保留只读判定。
- `internal_lab` 最高授权档位下上述操作不再直接拒绝：除 **DoS 须单独确认提醒**外，
  其余按 `references/common-environment-profile.md` 映射表放开；弱口令仅测试账户、
  未授权访问仍为只读判定。

## 建议流程

完整的二维路由用法、阶段流程、与 AI 智能体的协作方式和新人上手路径，请参阅 `docs/usage-guide.md`。

1. 在 `security-assessment/references/config-scope.example.yaml` 副本的 `environment` 段判定档位；
   `internal_lab` 需显式声明 `profile: internal_lab` 并登记五项核实（风险提示项，不降级），`standard` 需填写授权与范围登记。
2. `standard` 档位填写 `security-assessment/templates/authorization-scope.md` 并取得授权；
   `internal_lab` 档位填写该模板「环境档位声明」章节留痕（免书面授权）。
3. 在配置副本中选择任务类型与目标类型；`internal_lab` 档位按
   `references/common-environment-profile.md` 映射表整体放开默认禁用项。
4. 按 `references/tasks-*.md` 对应流程执行，加载 `references/targets-*.md` 目标适配与
   `references/techniques-*.md` 漏洞技术库。
5. 全程走 `references/common-*.md` 底座：环境档位 → 授权 → 资产侦察 → 证据定级 → 验证边界 → 报告 → 整改。
6. 记录观察结果和证据，敏感数据控制在最小范围，并按授权要求安全处置。

本目录中的材料仅提供工作框架，不代表已获得测试任何系统的授权。
