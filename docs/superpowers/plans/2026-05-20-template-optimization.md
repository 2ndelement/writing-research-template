# Writing Research Template Optimization Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Improve the template into a complete, reusable long-form writing and research workspace with clearer onboarding, stronger evidence chains, and a minimal end-to-end example.

**Architecture:** Keep the current directory structure and add only focused files that improve navigation, evidence traceability, and example-based onboarding. Strengthen existing templates and docs without renaming files, so existing references remain valid.

**Tech Stack:** Markdown, CSV, Claude Code project agents, Claude Code project skills, Git/GitHub CLI.

---

## File structure

- Create `docs/00_start_here.md` as the first-hour guide for new projects.
- Modify `README.md` to point users to the first-hour guide and summarize the workflow without duplication.
- Modify `docs/00_overview.md` and `docs/01_workflow.md` to connect stages to concrete templates, agents, and audits.
- Modify `docs/02_research.md` to include lightweight search logging, screening, and claim-evidence synthesis.
- Modify `docs/05_ai_collaboration.md` to mention project-level skills and when to use agents.
- Create `templates/project_index.md` as a copied per-project dashboard.
- Create `templates/search_log.md` for lightweight research traceability.
- Create `templates/claim_evidence_matrix.csv` to connect claims, sources, draft sections, support level, and actions.
- Modify `templates/source_note.md` to link sources to supported claims and draft sections.
- Modify `templates/citation_audit.md` to include locator and support rationale.
- Modify `rules/final_review_checklist.md` to include evidence-chain and search-log checks.
- Create `examples/minimal_longform_project/` with a small, non-fabricated example that uses placeholder citations and explicit verification markers.
- Initialize Git, commit all template improvements, create a new GitHub repository, and push after user confirms visibility.

## Tasks

### Task 1: Add onboarding guide

**Files:**
- Create: `docs/00_start_here.md`
- Modify: `README.md`
- Modify: `docs/00_overview.md`

- [ ] Write `docs/00_start_here.md` with a first-hour workflow.
- [ ] Update README quick start to point to the guide.
- [ ] Update overview to explain the navigation hierarchy.
- [ ] Verify links reference existing files.

### Task 2: Strengthen workflow docs

**Files:**
- Modify: `docs/01_workflow.md`
- Modify: `docs/02_research.md`
- Modify: `docs/05_ai_collaboration.md`

- [ ] Add a stage-to-artifact table to `docs/01_workflow.md`.
- [ ] Add lightweight search and screening guidance to `docs/02_research.md`.
- [ ] Add agent and skill usage guidance to `docs/05_ai_collaboration.md`.
- [ ] Verify guidance stays generic for long-form writing.

### Task 3: Add evidence-chain templates

**Files:**
- Create: `templates/project_index.md`
- Create: `templates/search_log.md`
- Create: `templates/claim_evidence_matrix.csv`
- Modify: `templates/source_note.md`
- Modify: `templates/citation_audit.md`

- [ ] Create project index template.
- [ ] Create search log template.
- [ ] Create claim-evidence matrix template.
- [ ] Add supported claims and draft linkage fields to source notes.
- [ ] Add locator and support rationale fields to citation audit.

### Task 4: Tighten final review rules

**Files:**
- Modify: `rules/final_review_checklist.md`
- Modify: `rules/citation_rules.md`
- Modify: `rules/evidence_rules.md`

- [ ] Add checks for search logs, claim-evidence matrix, and source-note linkage.
- [ ] Keep rules concise and non-academic-specific.
- [ ] Verify no rule requires unnecessary work for simple essays.

### Task 5: Add minimal end-to-end example

**Files:**
- Create files under `examples/minimal_longform_project/`

- [ ] Add an example README explaining that the example uses placeholders and verification markers.
- [ ] Add sample brief, research question, search log, source note, claim-evidence matrix, outline, draft excerpt, citation audit, revision log, and final checklist.
- [ ] Use non-fabricated placeholder citation keys such as `SOURCE_A_TODO` and mark all claims as examples or TODO verify.
- [ ] Verify the example demonstrates template flow without pretending to provide real evidence.

### Task 6: Verify local template quality

**Files:**
- All modified files

- [ ] Run `find . -maxdepth 4 -type f | sort` to inspect file set.
- [ ] Run `grep -R "TODO\|TBD" docs rules templates README.md examples/minimal_longform_project` and confirm all remaining markers are intentional template placeholders.
- [ ] Run `npx skills list --json` and confirm project skills still load.
- [ ] Inspect Git status after initializing Git.

### Task 7: Publish to GitHub

**Files:**
- Git repository metadata

- [ ] Initialize Git if needed.
- [ ] Create a commit containing the optimized template.
- [ ] Ask user to confirm repository visibility: public or private.
- [ ] Run `gh repo create <repo-name> --source=. --remote=origin --push --public` or `--private` after confirmation.
- [ ] Return the GitHub repository URL.
