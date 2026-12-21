# Paper and supervisor discovery

Use this reference to turn a calibrated direction into paper searches, choose search platforms, find strong papers, and identify potential supervisors.

## Convert interests into a search specification

Represent the interest as:

- core problem or phenomenon
- target population/domain/data
- methods or theoretical lens
- desired contribution
- exclusions
- time window and language constraints

Generate synonyms, adjacent concepts, and 3–8 Boolean queries. Use the CV only as evidence of capability, not as a constraint that prevents exploration.

## Let the user confirm the discovery ecosystem

Offer a short recommendation based on discipline. Show the proposed list and ask the user to `确认 / 增加 / 删除 / 调整优先级`. Do not finalize the related-paper set until the user confirms the search scope.

| Field | Useful discovery/index sources | Useful venue/full-text sources |
| --- | --- | --- |
| Cross-disciplinary | Google Scholar, OpenAlex, Semantic Scholar, Crossref, Web of Science, Scopus | Publisher pages and institutional repositories |
| Computer science/AI | DBLP, OpenAlex, Semantic Scholar | ACM Digital Library, IEEE Xplore, ACL Anthology, OpenReview, arXiv, official conference proceedings |
| Biomedical/life science | PubMed/MEDLINE, Europe PMC, Web of Science, Scopus | Journal sites, bioRxiv/medRxiv; use Cochrane for systematic-review evidence when relevant |
| Engineering | Web of Science, Scopus, Engineering Village | IEEE Xplore, ACM Digital Library, society/publisher proceedings |
| Economics/business | EconLit, RePEc, Google Scholar, Scopus/Web of Science | NBER, SSRN, journal and society pages; FT50/UTD24 are journal lists, not paper-quality proof |
| Social science/humanities | Web of Science, Scopus, Google Scholar, discipline databases | JSTOR, Project MUSE, SSRN and field-specific repositories |

Do not assume database access. Prefer canonical, accessible primary pages and DOI records. A preprint can establish recency but does not equal peer review.

## Starter venue menus

These are discovery menus, not permanent rankings. At runtime verify current venue names, scope, proceedings, journal status, and field norms. Ask the user whether the menu matches their subfield.

| Subfield | Suggested high-signal starting venues |
| --- | --- |
| NLP / computational linguistics | ACL, EMNLP, NAACL, EACL, AACL, COLING, TACL, Computational Linguistics; separate main-conference papers from Findings/workshops |
| General machine learning | NeurIPS, ICML, ICLR, AISTATS, UAI, JMLR, TMLR; verify whether theory, methods, or application venues fit the question |
| Computer vision | CVPR, ICCV, ECCV, TPAMI, IJCV |
| Information retrieval / web / data mining | SIGIR, KDD, The Web Conference, WSDM, CIKM, TKDE, TOIS |
| HCI / human-centered AI | CHI, CSCW, UIST, IUI, TOCHI; include domain-specific HCI venues when relevant |
| Robotics / embodied AI | RSS, ICRA, IROS, CoRL, TRO, IJRR |
| Security / privacy | IEEE S&P, USENIX Security, CCS, NDSS; add field-specific privacy, cryptography, or systems venues as needed |
| Systems / networking | SOSP, OSDI, NSDI, USENIX ATC, SIGCOMM; adapt for databases, architecture, or distributed systems |
| Software engineering | ICSE, FSE, ASE, TSE, TOSEM |

For biomedical, engineering, economics, management, social science, and humanities, start from authoritative field indexes and society/publisher sources, then create a subfield-specific journal/conference list rather than copying the CS model. Examples:

- biomedical/life science: PubMed/MEDLINE, Europe PMC, ClinicalTrials.gov when relevant, field society journals, and systematic-review sources; journal prestige does not replace study-design appraisal
- engineering: IEEE/ACM or the relevant professional society, Engineering Village, Web of Science/Scopus, and discipline-specific flagship journals/conferences
- economics: EconLit, RePEc, NBER/CEPR where relevant, general journals plus field journals; working papers and peer-reviewed versions must be labeled separately
- business/management: field journals plus current FT50/UTD24 discovery lists where useful; a list inclusion is not paper-quality proof
- social science/humanities: field bibliographies, Web of Science/Scopus where appropriate, JSTOR, Project MUSE, SSRN, books/presses, archives, and local-language sources according to discipline

Output the exact proposed source/venue menu before searching deeply and ask: `这个清单是否符合你的学科？需要增加、删除或调整哪些平台/会议/期刊？`

## Define “top paper” before ranking

Rank papers on multiple axes:

- direct relevance to the applicant's question
- venue standing in that discipline, verified from a current authoritative list when used
- methodological credibility and transparency
- recency for fast-moving topics
- field-normalized influence, not raw citations alone
- usefulness for identifying active research groups

Do not label a paper “top” solely because of a famous publisher, high citation count, or an unverified ranking. Build a broad seed set, then retain a smaller core set with stated reasons and limitations.

## Paper relevance confirmation gate

Before using papers to identify supervisors or shape an RP, show a candidate table containing title, year, venue/status, research question, method/data, direct relevance, limitation, candidate authors/labs, and canonical link. Ask the user to mark each paper:

- `核心相关`: may drive supervisor discovery and RP positioning
- `背景相关`: useful context but not a main matching signal
- `排除`: wrong scope, method, domain, or quality
- `待确认`: user wants to inspect it first

Do not treat `待确认` or `排除` papers as evidence of supervisor fit.

## From papers to supervisors

For each core paper:

1. Verify the canonical record, authors, affiliations, year, and venue.
2. Identify corresponding author when explicitly marked.
3. Inspect senior/lab leadership roles separately; corresponding author conventions vary by field.
4. Open the official faculty/lab page and verify current position and supervision eligibility.
5. Search the official page, lab news, and official vacancy/program pages for recruiting language.
6. Record one recruitment state with evidence date:
   - `明确招收`: current-cycle official PhD opening or invitation with a still-actionable date or deadline
   - `可能招收`: active lab/program but no explicit current opening
   - `未说明`: no reliable statement found
   - `明确不招`: current explicit negative statement
   - `信息过期`: relevant statement is dated or refers to a closed cycle
7. Record funding evidence separately from recruitment evidence.

An explicit current official recruiting statement is the strongest positive capacity signal, but it is not a guaranteed place. Check whether it is still current, tied to a specific project, conditional on funding, restricted by eligibility, or already closed.

## Team-publication stability

Assess the lab/team, not only the professor's raw paper count. Review the last 3–5 years with field-appropriate norms:

- continuity of relevant output across years
- quality and relevance of venues and work
- whether the same research direction is sustained rather than incidental
- evidence of student/postdoc participation and progression where public
- collaboration concentration and dependence on one external group
- recent grants/projects only as supporting evidence, not publication substitutes

Report `强 / 中 / 弱 / 证据不足`, with dated sources. This is a proxy for the future research environment, not a prediction or promise that the applicant will publish.

## Supervisor shortlist output

For each candidate include: institution, official profile, 2–4 fit themes, 2–3 recent relevant papers, team-publication stability, recruitment state, quoted/paraphrased evidence, evidence URL, access date, funding note, risks, and next verification action.

Do not shortlist an author solely because they corresponded on a relevant paper. Confirm current faculty/lab role, PhD supervision route, program eligibility, and whether the applicant could actually apply to that person. Present the shortlist for `确认保留 / 暂缓 / 删除`; only confirmed targets advance to final tailoring.

## Reusable sub-prompt

> Turn the applicant's research interest and CV evidence into a multi-database paper search. First show a field-specific source and venue menu and obtain user confirmation. Then show candidate papers for `核心相关 / 背景相关 / 排除 / 待确认`; do not finalize the core set without user confirmation. Trace confirmed core papers to current official profiles and assess direction fit, 3–5 year team-publication stability, supervision eligibility, current-cycle recruiting evidence, and funding separately. Present supervisors for `确认保留 / 暂缓 / 删除`; only confirmed targets advance to final tailoring.
