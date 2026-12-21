# Application dashboard panel

Use this reference when the user wants a dashboard, panel, kanban, interactive tracker, or a clearer alternative to Excel.

## Default delivery

Start from `assets/application-dashboard/index.html`. Copy it into the user's working output and replace the fictional seed records with the user's verified application records. Keep the source template fictional and privacy-safe.

The dashboard is the default visual operating surface. Use `assets/application-tracker.xlsx` only when the user explicitly requests Excel, needs spreadsheet formulas, or needs a bulk-edit/import table.

## Required dashboard views

- `总览看板`: headline counts, nearest deadline, target kanban, near-term actions, and confirmation gates.
- `目标清单`: one row per program-supervisor pair with region, stage, tier, recommendation coefficient, deadline, and next action.
- `全部待办`: task, linked target, owner, status, and follow-up date.

Do not add decorative charts that do not change a decision. The first screen should answer: what is active, what is due next, what needs user confirmation, and which target should move now.

## Data rules

- Keep one target record per program-supervisor pair.
- Preserve the scoring, tier, confirmation, funding, visa, and evidence rules in `07-tracker-funding.md`.
- A compact card may show only the decision fields, but the saved target record must retain supporting evidence needed for the current task.
- Dates use `YYYY-MM-DD` in saved data and are rendered as dates in the interface.
- Never preload private applicant data into a reusable or distributable copy.
- The template saves edits in browser local storage and supports JSON backup/import. Explain that the data remains device-local unless the user chooses another storage method.
- The dashboard never sends email, submits applications, or marks either action complete without user confirmation.

## Handoff check

Before delivery, verify that:

1. filtering changes the visible target cards;
2. target create, edit, and delete actions persist after refresh;
3. completing a task updates both the task list and confirmation progress;
4. JSON export and re-import preserve targets and tasks;
5. the layout remains usable on desktop and mobile widths;
6. all bundled examples are fictional and clearly labeled.
