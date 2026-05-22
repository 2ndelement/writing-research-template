# CLAUDE.md

This repository is a generic writing and research workspace for articles, essays, papers, reports, and other long-form writing.

## Primary goals

- Keep writing and research work organized, reproducible, and version-controlled.
- Use AI as an assistant for search planning, summarization, outlining, drafting, editing, review, and evidence audits.
- Do not let AI invent citations, quotations, facts, data, equations, URLs, or results.
- Prefer structured, editable, reusable artifacts over one-off chat answers.

## Language

- Communicate in the user's language by default.
- Preserve source titles, citation keys, filenames, technical terms, and proper nouns in their original form unless the user requests translation.
- Use precise, restrained prose for academic or professional writing.
- Avoid exaggerated claims unless they are directly supported by evidence.

## Repository organization

Use the existing directory structure:

- `docs/` — reusable workflow guidance.
- `rules/` — quality rules and review checklists.
- `templates/` — blank formats for briefs, notes, outlines, logs, audits, and decisions.
- `notes/` — AI usage logs, decisions, and working notes.
- `drafts/` — article, paper, essay, or report drafts.
- `references/` — BibTeX files and source metadata.
- `assets/source/` — editable figure, table, diagram, or data sources.
- `assets/generated/` — generated intermediate outputs.
- `assets/final/` — final submission-ready assets.

## AI usage rules

- Treat AI output as a draft, not authority.
- All factual claims, citations, quotations, numbers, comparisons, and results must be verified by reliable sources or user-provided material.
- Never fabricate references, paper titles, authors, venues, URLs, quotations, equations, datasets, statistics, or results.
- If a claim cannot be verified, mark it as `TODO: verify` rather than guessing.
- When adding citations, cite only sources present in `references/`, copied source notes, or sources explicitly provided by the user.
- Keep an AI usage record in `notes/ai_usage_log.md` when AI materially contributes to research, writing, editing, figures, analysis, or review.
- For substantial decisions, create or update a decision record in `notes/decisions.md` or `templates/decision_record.md` format.

## Research rules

- Use structured source notes for important materials.
- Separate author claims from independently verified evidence.
- Track relevance, limitations, and uncertainty for each important source.
- Prefer primary sources when possible.
- Do not rely on abstracts alone for claims about methods, evidence, or conclusions.

## Writing rules

- Start with a brief, research question, and outline before drafting long sections.
- Keep each paragraph focused on one main idea.
- Make claims concrete: state scope, condition, evidence, and limitation where relevant.
- Avoid unsupported words such as “significant”, “novel”, “proves”, “definitive”, or “state-of-the-art” unless evidence supports them.
- Preserve the user's intended meaning during style edits.

## Citation rules

- Every citation should support the exact claim it is attached to.
- Page numbers or section markers are required for direct quotations when available.
- Do not add a citation only because a source is topically related.
- If citation support is weak or uncertain, mark it clearly for review.

## Figure and table rules

- Prefer reproducible figures and tables generated from source data or editable source files.
- Store editable sources in `assets/source/`, generated outputs in `assets/generated/`, and final assets in `assets/final/`.
- Figure and table labels should be short, consistent, and readable.
- Do not hardcode final numbers without documenting the source and reason.

## Default assistant behavior

When the user asks to work on a writing or research task:

1. Identify the stage: brief, research, source notes, outline, drafting, revision, citation audit, evidence audit, figure/table preparation, or final review.
2. Use the relevant template, rule, or workflow document.
3. Prefer creating or updating structured files over giving only chat advice for substantial work.
4. Ask only when a missing decision blocks progress.
5. Mark uncertainty explicitly and avoid unsupported claims.
