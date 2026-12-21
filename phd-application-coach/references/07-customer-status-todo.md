# Customer status, confirmation queue, and TODOs

Use this reference whenever reporting progress or updating the tracker. The applicant should be able to tell what to do next without reconstructing the workflow.

## Status card

Show:

| Field | Required content |
| --- | --- |
| Current date / intake | exact current date and intended intake |
| Current stage | readiness, direction, paper search, target confirmation, tailoring, outreach, application, interview, decision, or enrollment |
| Completed | concrete artifacts or verified decisions |
| Next milestone | nearest official deadline or labeled estimated window |
| Next 3 actions | ordered, specific, and owned |
| Waiting on | user, referee, supervisor, school, test provider, visa authority |
| Confirmation required | paper sources, core papers, target list, CV, RP, outreach email |
| Blockers | missing evidence or external dependency |

## TODO schema

Every active task must include:

- task and linked school/supervisor
- owner: `用户 / Skill / 推荐人 / 导师 / 学校 / 第三方`
- status: `未开始 / 进行中 / 待用户确认 / 待外部回复 / 已完成 / 暂缓 / 阻塞`
- due or follow-up date
- dependency and confirmation gate
- one next action
- evidence or official link when the task depends on a rule or date

Examples include confirming the venue list, confirming core papers, confirming supervisors, preparing a target package, reviewing an email, manually sending an approved email, waiting for a reply, scheduling an interview, preparing interview questions, submitting the portal, and waiting for a decision.

## Target confirmation message

Before tailoring a final package, present each target in this form:

> `[Professor / Program]`: fit summary; team-publication stability; recruiting evidence and date; funding/visa issue where applicable; recommendation coefficient; `建议保留 / 暂缓 / 建议删除`; unresolved risks.  
> `需要用户选择`: 确认保留 / 暂缓 / 删除.

Only `确认保留` targets proceed to final supervisor-specific CV/RP/outreach tailoring.

## Outreach readiness message

After tailoring, report:

> `[Professor]`：导师匹配已确认；CV `[version]` `[待确认/已确认]`；RP `[version]` `[待确认/已确认]`；套磁信 `[version]` `[待确认/已确认]`；建议发送 `[建议/暂缓/不建议]`；理由 `[evidence-based reason]`；下一步 `请用户审阅并决定是否手动发送`.

Never say an email was sent unless the user reports that they manually sent it. Never infer a reply from silence.

## Follow-up logic

- A sent email creates a follow-up task only after the user supplies or confirms the send date.
- A common follow-up interval can be suggested, but official instructions and deadlines take precedence.
- A supervisor reply creates a new decision task: positive, neutral/clarification, negative, or automated. Do not classify ambiguous wording without showing it to the user.
- Interview and decision windows should be official where possible; otherwise label estimates clearly.

## Reusable sub-prompt

> Show the applicant's current-stage status card, nearest application round, next three actions, waiting items, blockers, and mandatory confirmation queue. Maintain one owned TODO per action with status, date, dependency, and next step. Require user confirmation of core papers, target supervisors, target-specific CV/RP, and outreach email. Recommend whether to send, but never send or claim that a message was sent.
