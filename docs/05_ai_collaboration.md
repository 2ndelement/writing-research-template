# AI Collaboration Guide

AI can accelerate writing and research, but it must not replace verification.

## Good AI tasks

- Generate outline alternatives from a brief.
- Summarize user-provided sources.
- Identify weak claims and missing evidence.
- Improve paragraph clarity.
- Create revision checklists.
- Compare argument structures.
- Convert source notes into a claim-evidence matrix.

## Risky AI tasks

- Supplying citations without a source boundary.
- Inventing examples, statistics, quotations, or URLs.
- Making claims about sources it has not read.
- Rewriting technical claims without preserving conditions and limitations.
- Treating search snippets or abstracts as full evidence for methods, results, or conclusions.

## Recommended subagents

- Use `research-reviewer` for research question and argument review.
- Use `citation-auditor` for citation support checks.
- Use `structure-editor` for outline and organization review.
- Use `style-editor` for clarity and tone.
- Use `evidence-checker` for factual claim audits.

## Recommended project skills

Use project skills when the task needs a repeatable research workflow:

- `research-ops` for evidence-first current-state research.
- `paper-lookup` for DOI, PMID, arXiv, Crossref, PubMed, OpenAlex, Semantic Scholar, CORE, and Unpaywall lookups.
- `openalex-database` for scholarly discovery, citation analysis, and bibliometric checks.
- `arxiv-database` for arXiv preprint searches.
- `citation-management` for BibTeX, DOI metadata, duplicate checks, and citation validation.
- `scholar-evaluation` for structured evaluation of scholarly work.
- `deep-research` or `exa-search` only when the required external tools are configured and the user needs current multi-source research.

## Logging AI use

Record material AI contributions in `notes/ai_usage_log.md` for actual writing projects, especially when AI helps with research synthesis, drafting, revision, figures, or evidence review.

For this template repository itself, avoid filling the log with initialization or scaffolding activity unless the project owner explicitly wants template-construction history recorded.
