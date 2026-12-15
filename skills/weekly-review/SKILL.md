---
name: weekly-review
description: Weekly review built from evidence, not memory - reads git history and vault task notes for each context in the workflow profile (job, internship, thesis, learning), then reports what shipped, what stalled, and the top 3 priorities for next week, kept separate per context. Use for "weekly review", "what did I get done this week", "plan next week", "prep my Friday/Monday standup", or "how is my thesis progress this week". Do NOT use for writing a single supervisor message (internship-communication), study plans (learning-roadmap), plugin audits (skill-health-check), or reviewing code (backend-code-review).
version: 1.0.0
author: Sothy Eng
---

# Weekly Review

## Purpose
Turn a week of scattered work across several contexts into one honest report: every claim backed by a commit or a vault note, every context kept apart, next week ranked against the profile's priorities.

## When to use
- End-of-week or start-of-week review, across all contexts or one.
- "What did I actually get done?" when memory is fuzzy.
- Prepping a standup or progress update from real activity.

## When not to use
- One message to a supervisor or team → `internship-communication`.
- Planning what to study → `learning-roadmap`.
- Auditing the plugin itself → `skill-health-check`.

## Workflow
1. Read `docs/workflow-profile.md`. If it is missing, contradicts this request, or was last updated more than ~3 months ago, confirm or update it with the user first. Take the context list, the "Weekly review sources" table, and "Current priorities" from it.
2. Pick the window: the last 7 days unless the user gives dates. Pick the contexts: all rows in the sources table, or just the one named.
3. Per context, collect evidence read-only:
   - Git: `git -C <repo> log --since="<window start>" --author="$(git -C <repo> config user.name)" --date=short --format="%h %ad %s" --no-merges`, plus `git -C <repo> status --short` for unfinished work.
   - Vault: read the context's task and tracker notes in its vault folder; take items whose status or date changed in the window.
   - A source that is missing or has no `[add]` path yet: say "no source for <context>" and ask the user for one line instead of guessing.
4. Group evidence into: **shipped** (merged or finished), **in progress** (commits or open tasks with no finish), **stalled** (task open and untouched all window, or blocked).
5. Rank next week: at most 3 items per context, ordered by the profile's "Current priorities", then deadlines in the notes, then stalled items that block others.
6. Report per context, in profile priority order. Close with the 1-3 decisions only the user can make.

## Adaptation rules
- Contexts, repos, and vault folders come from the profile; a role that ended (see "Completed / paused workflows") is skipped.
- Thesis context: add which experiment, dataset version, or chapter moved, and whether any quoted number is not yet reproducible.
- Learning context has no repo: use vault notes only, and count small runnable exercises, not hours.

## Output
Follow the profile's Output style: answer first, one screen per context at most. Draft a standup or status message only when asked.

## Rules and constraints
- Read-only: never commit, push, or edit repos; write a weekly note to a vault folder only after the user says yes, in that context's own folder.
- Every shipped or in-progress item cites a commit hash or a vault note. No evidence, no claim; never pad a thin week.
- Keep contexts apart: job code, names, and internal URLs never appear in internship or thesis sections, and never paste secrets or customer data.
- Do not judge effort or hours from commit counts; report what changed, not how busy it looked.

## Quality checklist
- [ ] Each item carries a commit hash or vault note reference.
- [ ] Contexts are in separate sections with no shared details.
- [ ] Next-week list is at most 3 per context and follows profile priorities.
- [ ] Missing sources were named, not filled in.
- [ ] Nothing was written to a repo or vault without approval.

## Lessons learned

Record improvements after real usage (maintained via `continuous-improvement`). Format:

- `<date>` — `<what happened>` → `<change made to this SKILL.md>`

(empty — entries appear after real usage)
