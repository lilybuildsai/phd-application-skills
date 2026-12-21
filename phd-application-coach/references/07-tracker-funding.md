# Application tracker, recommendation coefficient, and funding

Use this reference to create or update the final application workbook.

## Required core columns

Preserve these columns in this order because they are the user's compact operating view:

`学校 | 教授 | 套磁 | 反馈 | 官网提交 | 方向 | 论文 | 邮箱 | 链接 | note | 推荐系数`

Add these execution fields when building the reusable workbook:

`国家/地区 | 项目/院系 | 入学时间 | 申请截止 | 当前阶段 | 优先级 | 最近联系 | 下一步 | 跟进日期 | 招生状态 | 招生证据日期 | 资助要求 | 资助来源 | 资助状态 | 签证/入境路径 | 签证状态 | 资金证明 | 签证风险/限制 | 签证官方链接`

Also track:

`申请层级 | 分层依据 | 定制CV版本 | 定制RP版本 | 主要申请轮次 | 预计面试/结果时间 | 时间依据链接 | 论文清单确认 | 导师名单确认 | CV确认 | RP确认 | 套磁信确认 | 建议发送`

`申请层级` is `冲 / 稳 / 保 / 待定`; it measures relative admission risk and is not calculated from the five-star coefficient alone. Dates or windows must be labeled as official, estimated, or unpublished.

Keep one application/supervisor combination per row. When one program has several supervisors, use separate rows so outreach and evidence remain traceable.

## Recommendation coefficient

Use four transparent 0–5 component scores and compute a recommendation coefficient with a maximum of five stars. Store the result as a numeric value from 0.0 to 5.0 and display it with one decimal place, for example `4.6 ★`, so it remains sortable. Do not score a component until its evidence has been checked.

| Component | 0 | 3 | 5 |
| --- | --- | --- | --- |
| 方向/RP匹配 | incompatible or no evidence | adjacent topic/method with a plausible bridge | direct question and method fit; RP clearly extends verified recent work |
| 招生证据 | explicitly not recruiting | active lab/program but no current explicit opening | current official page explicitly recruits PhD applicants |
| 近年发表 | inactive, irrelevant, or unverified | steady relevant team output | sustained strong relevant team output in the last 3–5 years with continuity, field-appropriate quality, and student/team participation evidence |
| 资助可行性 | no funding or applicant ineligible | competitive/uncertain funding route exists | explicit fully funded position or verified guaranteed full funding |

Use intermediate values 1, 2, and 4 when the evidence falls between anchors. Judge publication quality by relevance, venue norms, methodological credibility, recency, and research leadership—not raw paper count alone.

When `方向/RP匹配`, `近年发表`, and `招生证据` are each strongly evidenced, mark the row `理想导师候选`. This label summarizes the three-part thesis; it does not override funding, visa, eligibility, or user confirmation.

Weights:

- `中国内地`: 方向/RP匹配 50%, 招生证据 30%, 近年发表 20%; ignore funding.
- `中国香港/中国澳门/其他海外`: 方向/RP匹配 45%, 招生证据 25%, 近年发表 20%, 资助可行性 10%.

Formula logic:

```text
domestic_base = fit*0.50 + recruiting*0.30 + publication*0.20
overseas_base = fit*0.45 + recruiting*0.25 + publication*0.20 + funding*0.10
```

- Leave `推荐系数` blank when any required component is blank.
- If `招生评分=0`, cap the coefficient at 2.9 stars.
- For Hong Kong, Macao, and overseas targets, if `资助评分=0`, cap the coefficient at 2.4 stars.
- Suggested interpretation: 4.3–5.0 strong recommendation; 3.5–4.2 recommendation; 2.8–3.4 backup; below 2.8 low priority. A high score supports prioritization, not an admission-probability claim.

## School tier and score are different

- `推荐系数`: whether the target is attractive and feasible enough to prioritize, based on fit, recruiting, output, and overseas funding.
- `申请层级`: relative admission risk, based on profile competitiveness, hard eligibility, program selectivity, verified supervision capacity, multiple-supervisor resilience, funding competition, deadlines, and visa constraints.

A target can be `4.7 ★ + 冲` when fit is excellent but admission is highly selective. A lower-star target should not become `保` merely because it is less prestigious. Explain every tier and use `待定` while material evidence is missing. Never use `保录` or guarantee language.

Keep the four component columns visible or clearly documented so the score remains auditable.

## Mandatory score explanation in chat

Whenever the skill calculates or updates `推荐系数`, reproduce the scorecard required by `SKILL.md` in the user-facing response. Include each 0–5 component, weight, weighted contribution, concrete evidence, official source, and access date. Do not make the user open Excel to discover why a target received its stars.

Visa/entry feasibility is a separate gate, not a fifth score component. Keep the requested weights unchanged. If there is no plausible immigration route, flag the application as not actionable even if its academic score is high.

## Status semantics

- `套磁`: 未联系 / 已草拟 / 已发送 / 已跟进 / 不联系
- `反馈`: 未回复 / 积极 / 中性 / 拒绝 / 自动回复 / 需澄清
- `官网提交`: 未开始 / 准备中 / 已提交 / 补材料 / 完成 / 放弃
- `当前阶段`: 调研 / 拟联系 / 等待回复 / 准备申请 / 已提交 / 面试 / Offer / 拒绝 / 放弃
- `招生状态`: 明确招收 / 可能招收 / 未说明 / 明确不招 / 信息过期
- `资助状态`: 待核验 / 可申请 / 自动考虑 / 已申请 / 已获得 / 未获得 / 不适用
- `签证状态`: 未核验 / 准备中 / 已申请 / 已获批 / 被拒 / 无需 / 需专业咨询
- `论文清单确认`: 待确认 / 已确认 / 需调整
- `导师名单确认`: 待确认 / 确认保留 / 暂缓 / 删除
- `CV确认`, `RP确认`, `套磁信确认`: 待确认 / 需修改 / 已确认
- `建议发送`: 建议 / 暂缓 / 不建议

Dates must be typed as dates. Keep URLs and emails as text/hyperlinks. Do not store “yes” unless the underlying event and date are known.

## Domestic and overseas funding branch

Default interpretation, unless the user says otherwise:

- `国内`: 中国内地. Funding analysis is optional; set `资助要求=非必需` and `资助状态=不适用` when the user does not want to track it.
- `港澳及海外`: funding analysis is required. Verify tuition waiver, stipend/scholarship, RA/TA, supervisor or project funding, separate scholarship deadlines, eligibility restrictions, duration, renewal conditions, and whether admission is conditional on funding.
- For every Hong Kong, Macao, or overseas target, read [09-regional-funding-visas.md](09-regional-funding-visas.md), select the relevant region, and re-check all material rules on current official pages.

Do not equate “funded PhD program” with guaranteed funding for this applicant. Record the exact official evidence and deadline.

## Useful operating checks

- no serious target without an official profile link
- no `明确招收` without evidence date and URL
- no overseas/high-cost target without a funding status and funding score
- no Hong Kong, Macao, or overseas target without an identified visa/entry route, official link, proof-of-funds check, and risk status
- no sent email without a last-contact date
- no active row without a next action or follow-up date
- deadlines and follow-ups are sortable dates
- duplicate professor/program rows are flagged for review, not silently merged
- every serious target names the current CV and RP versions tailored for that supervisor
- every `冲/稳/保` label has a concise evidence-based rationale and no guarantee language
- no final target package without `导师名单确认=确认保留`
- no outreach row marked ready while CV, RP, or email remains unconfirmed
- no sent-email state unless the user supplied or confirmed the manual send date
- every active row has a major round/window classification and source, or `未公布`

## TODO sheet

Maintain a separate `待办清单` with one row per action:

`事项ID | 学校 | 教授 | 事项 | 责任人 | 状态 | 截止/跟进日期 | 确认门槛 | 前置依赖 | 下一步 | 依据链接 | note`

Use the owner and status semantics from [07-customer-status-todo.md](07-customer-status-todo.md). Sort attention by overdue official deadlines, waiting user confirmations, follow-ups due, and then preparation work. Never mark a task completed merely because a draft exists when user confirmation is required.

## Reusable sub-prompt

> Update the application tracker with one row per program-supervisor pair and a separate TODO sheet. Preserve the original operating columns, add a sortable five-star coefficient, separately justified `冲/稳/保`, application rounds, official/estimated date evidence, paper/target/CV/RP/email confirmation states, send recommendation, and target document versions. Require `导师名单确认=确认保留` before final tailoring and all document confirmations before describing outreach as ready. Show the full scorecard in chat, treat team-publication stability as the recent-publication evidence, and never mark email sent unless the user confirms manual sending.
