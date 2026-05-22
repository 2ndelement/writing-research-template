# Writing Workflow

Use this workflow for articles, essays, reports, papers, white papers, and other long-form writing.

| Stage | Purpose | Main artifacts | Useful review |
| --- | --- | --- | --- |
| 1. Brief | Define audience, purpose, central message, scope, constraints, deadline, and output format. | `templates/article_brief.md`, `templates/project_index.md` | `research-reviewer` for scope risks |
| 2. Research question | Convert the broad task into answerable questions with assumptions and acceptance criteria. | `templates/research_question.md` | `research-reviewer` for answerability |
| 3. Source collection | Search deliberately and record what was searched, found, excluded, or still missing. | `templates/search_log.md`, `templates/source_note.md`, `templates/literature_matrix.csv` | `paper-lookup`, `openalex-database`, `arxiv-database`, `research-ops` when relevant |
| 4. Synthesis | Group sources by claim, disagreement, method, evidence type, limitation, or chronology. | `templates/claim_evidence_matrix.csv` | `evidence-checker` for weak or missing support |
| 5. Outline | Plan section order, paragraph functions, claims, and evidence needs before long drafting. | `templates/outline.md` | `structure-editor` for organization |
| 6. Drafting | Draft one section at a time and keep claims scoped to available evidence. | Files in `drafts/`, `templates/drafting_log.md` | `style-editor` after meaning and evidence are stable |
| 7. Revision | Revise in passes: structure, argument, evidence, citation, style, formatting, and final checks. | `templates/revision_log.md`, `templates/citation_audit.md` | `citation-auditor`, `evidence-checker`, `structure-editor`, `style-editor` |
| 8. Final review | Resolve verification markers, broken references, inconsistent labels, and remaining review notes. | `rules/final_review_checklist.md` | All relevant agents |

## Stage gates

- Do not start long drafting until the brief, research question, and outline exist.
- Do not strengthen a claim unless the claim-evidence matrix shows direct or clearly scoped partial support.
- Do not finalize citations until each citation has been checked against the exact claim it supports.
- Do not treat AI output as evidence. AI may help organize, critique, summarize provided material, or identify gaps.
