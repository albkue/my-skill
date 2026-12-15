---
name: claim-ledger
description: Keep a thesis claim ledger - one row per number or claim with its evidence (run, commit, seed, dataset version, or citation) and status - then audit a chapter for orphan claims, stale evidence, and unverified numbers, and turn verified rows into defense questions. Use for "check my chapter for unsupported claims", "which numbers can I defend", "add this result to the ledger", "prep defense questions from my results". Do NOT use for drafting or restructuring thesis text (thesis-helper), running or packaging experiments (applied-ai-delivery), or weekly progress (weekly-review).
version: 1.0.0
author: Sothy Eng
---

# Claim Ledger

## Purpose
Make every thesis claim defensible: each number or assertion maps to evidence that can be re-checked, and anything that cannot be re-checked is visible before an examiner finds it.

## When to use
- Auditing a chapter or section for unsupported numbers and claims.
- Recording a new result, citation, or finding as a ledger row.
- Before a supervisor meeting or defense: what is verified, what is not.

## When not to use
- Writing, editing, or structuring thesis prose → `thesis-helper`.
- Running experiments or producing the artifact → `applied-ai-delivery`, `car-part-retrieval`.
- Reporting the week's progress → `weekly-review`.

## Workflow
1. Read `docs/workflow-profile.md`. If it is missing, contradicts this request, or was last updated more than ~3 months ago, confirm or update it with the user first. Take the thesis repo and vault folder from "Weekly review sources".
2. Open the ledger at `<vault folder>\claims.md`. If it does not exist, say so and offer to create it with this table (create only after a yes):
   `| id | claim | chapter | evidence | status | checked |`
   Status is one of: `verified` (re-checked against evidence), `cited` (source named and read), `not yet reproducible`, `retracted`.
3. **Add mode** (user gives a result): ask only for missing evidence fields. Evidence for a number = run id or log path, commit hash, seed, config, dataset version. For a citation = authors, year, title, and where the claim appears in it. Add the row with `checked` = today.
4. **Audit mode** (user names a chapter or file): list every number, metric, comparison, and factual claim in the text. Match each to a ledger row. Report:
   - **Orphans**: claims with no row.
   - **Stale**: rows whose commit, config, or results file changed since `checked` (verify with `git -C <repo> log --oneline <hash>..HEAD -- <path>` or by re-reading the file).
   - **Mismatches**: text value differs from the ledger or evidence file.
   - **Weak**: `not yet reproducible` rows used in the text.
5. **Defense mode**: from `verified` and `cited` rows only, list likely examiner questions per claim (why this baseline, how was leakage avoided, what changes with another seed), each with the row id that answers it. Mark questions with no supporting row as gaps.
6. Offer ledger edits as a before/after diff; write only after approval, and note the change in the vault sync log if the project CLAUDE.md requires one.

## Adaptation rules
- Works for any evidence-based document (report, paper, capstone); the repo and vault folder come from the profile, never hard-coded.
- Qualitative claims (design rationale) need a citation or a logged decision (ADR), not a run.
- If the thesis has no results yet, the ledger holds cited background claims only; say so rather than inventing evidence.

## Output
Follow the profile's Output style: answer first. Audit: counts, then the findings table (orphans, stale, mismatches, weak) with row ids and exact quoted text. No rewrite of the chapter prose.

## Rules and constraints
- Never mark a row `verified` without reading the evidence yourself in this session; otherwise `not yet reproducible`.
- Never invent a run id, hash, seed, citation, or page number. Missing evidence is a finding, not something to fill in.
- Do not edit thesis text; propose wording fixes only as a one-line note per finding, handed to `thesis-helper`.
- Write nothing to the vault or repo without approval.

## Quality checklist
- [ ] Every audit finding quotes the exact text and names the row id or says "no row".
- [ ] `verified` rows were checked against evidence in this session.
- [ ] No fabricated evidence fields.
- [ ] Defense questions come only from rows that exist; gaps are labeled.
- [ ] No file changed without approval.

## Lessons learned

Record improvements after real usage (maintained via `continuous-improvement`). Format:

- `<date>` — `<what happened>` → `<change made to this SKILL.md>`

(empty — entries appear after real usage)
