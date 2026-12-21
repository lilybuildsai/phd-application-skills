# Supervisor-specific CV and research proposal

Use this reference after a paper/supervisor shortlist exists.

Do not create the final package until the user has marked the target supervisor `确认保留`. A draft fit note may be prepared before confirmation, but label it provisional.

## Rank fit before drafting

Assess each supervisor on:

- question fit
- method/data fit
- evidence that the topic is active in the last 3–5 years
- applicant capability bridge from verified CV evidence
- supervision eligibility and recruitment evidence
- program, location, deadline, and funding feasibility
- concentration risk: dependence on one supervisor, dataset, or funding source

Explain judgments; do not hide them inside a single opaque score. Keep a primary shortlist and a small backup list.

## Create one target package per supervisor

Never create one vaguely targeted CV/RP for several unrelated supervisors. For each serious program-supervisor pair, create a package manifest containing:

- target, program, language, intake, and document version
- verified fit thesis in one sentence
- 2–4 supervisor works or projects actually inspected
- applicant evidence selected for emphasis
- CV sections/bullets changed and why
- RP title, gap, methods, and fit section changed and why
- unresolved evidence, feasibility, and citation checks

The package must remain traceable to the master evidence record. If the overlap is too weak to support meaningful tailoring, downgrade or remove the target rather than manufacture alignment.

Use a change log like this:

| Document part | Supervisor signal | Applicant evidence | Targeted change | Truth boundary / unresolved item |
| --- | --- | --- | --- | --- |
| CV research interests | inspected theme or project | verified prior question/method | reorder or refine wording | no new expertise implied |
| CV research experience | method/data used by the lab | verified contribution | foreground the relevant bullet | preserve exact ownership and result |
| RP gap/question | recent paper limitation or open problem | capability bridge | focus the question and scope | distinguish inference from author claim |
| RP methods/feasibility | lab resources or program context | verified methods and realistic learning plan | select feasible method and timeline | do not assume access or supervision |

Use stable version names, for example `jone-doe_[program]_[supervisor]_cv_en_v1` and `jone-doe_[program]_[supervisor]_rp_zh_v1`. Increment the version when claims, direction, or target evidence changes materially.

After producing the package, set separate confirmation states for `CV`, `RP`, and `套磁信`: `待确认 / 需修改 / 已确认`. Do not merge these into one approval because the user may accept one artifact and revise another.

## Targeted CV update

For one selected target:

- move the most relevant interests, papers, and research experience earlier
- rewrite bullets for clarity using only verified evidence
- surface transferable methods when the topical match is adjacent
- remove low-value detail only from the targeted copy, not the master record
- retain accurate status labels and canonical links

Do not name-drop the supervisor in the CV unless the document convention or user request clearly calls for it.

Produce both Chinese and English target versions when the application workflow benefits from both. Chinese and English must be fact-equivalent, but they should follow natural conventions rather than literal sentence-by-sentence translation.

## Research proposal structure

Adapt to the program's instructions and word limit. A robust default is:

1. Working title
2. Problem and significance
3. Focused literature map and unresolved gap
4. Research question(s) and, where appropriate, hypotheses
5. Proposed data/materials and access constraints
6. Methodology and baselines/comparators
7. Evaluation or analysis plan
8. Expected contribution and negative-result value
9. Feasibility, ethics, risks, and mitigations
10. Indicative timeline
11. Fit with the supervisor/program
12. Verified references

The gap must follow from reviewed literature, not from the phrase “few studies.” The methods must answer the stated questions. Clearly distinguish proposed work from completed applicant work.

## Fit paragraph test

Every target-specific fit paragraph should connect:

`supervisor's verified recent work → unresolved opportunity → applicant's verified preparation → proposed collaboration path`.

If any link is missing, state the gap instead of fabricating fit.

## Bilingual RP rules

- Create `rp_[supervisor]_en` and `rp_[supervisor]_zh` from one evidence-backed outline.
- Keep research questions, novelty boundaries, data access, methods, ethics, limitations, timeline, and citations aligned across languages.
- Adapt terminology and rhetorical flow to the target program; do not translate citations, proper names, or technical claims inconsistently.
- Do not imply the supervisor endorsed the idea. Use fit language such as `could extend`, `would benefit from`, or `is aligned with` when supported.

## Reusable sub-prompt

> Using the verified supervisor evidence and applicant master record, produce a transparent fit analysis and one bilingual target package for this program-supervisor pair. Create Chinese and English targeted CVs by truthful selection, reordering, and emphasis. Draft fact-equivalent Chinese and English RPs whose gap is supported by the core literature, whose methods answer the research questions, and whose fit section cites inspected work. List every material change and its evidence. Mark unresolved feasibility, ethics, data-access, citation, and funding issues; remove the target if meaningful fit cannot be supported.
