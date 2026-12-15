---
name: work-cycle
description: One repeatable cycle for any work ticket, used for both the part-time job and the internship - intake, scope, plan, delegate to subagents, build, verify, hand off - with the active context's rules changing the gates (job - rollback and confirmation; internship - supervisor questions and ticket scope). Chooses which my-skill craft skill, installed skill, or subagent does each step so nothing is done twice. Use for "start this ticket", "work on this task", "how should I tackle this", "split this across agents", "resume where I left off". Do NOT use to ship one deliverable through production with validation checkpoints (production-delivery), for a single craft task like one review or one debug (backend-code-review, backend-debugging), or for thesis experiments (applied-ai-delivery).
version: 1.0.0
author: Sothy Eng
---

# Work Cycle

## Purpose
One workflow for every ticket. The steps never change; the active context only changes the gates and who gets informed. Subagents are used where they save the user time, never where they blur contexts.

## When to use
- Starting, resuming, or splitting up any job or internship ticket.
- Deciding whether to do a step yourself, call a my-skill craft skill, use an installed skill, or send a subagent.

## When not to use
- A ticket that must go to production with +1h/+24h/+48h validation → `production-delivery` (this cycle feeds it at the Plan step).
- One craft task with no sequencing → that craft skill directly.
- Thesis work → `applied-ai-delivery`, `car-part-retrieval`.

## Workflow
1. **Context.** Read `docs/workflow-profile.md` (if it is missing, contradicts the request, or is over ~3 months old, confirm it first) and `docs/active-context.md`. Take that context's rules and the "Working habits" section as the gate settings for this cycle. A request that clearly belongs to another context uses that one.
2. **Resume check.** If a resume note for this ticket exists in the context's vault folder, read it and continue from its "next step" instead of restarting.
3. **Intake.** Restate the ticket in two sentences with acceptance criteria. Missing criteria: job, ask the user; internship, list them as questions for the supervisor, max 3. Stop here until the scope is agreed.
4. **Understand.** Read the code area before changing it: `graphify query` if `graphify-out/` exists, otherwise a read-only search. For 3 or more independent areas, send read-only subagents (see step 6).
5. **Plan.** Smallest safe change first, as ordered slices that can each be tested. Bigger than one sitting or touching deploy: hand the slices to `production-delivery`. Show the plan and wait for a yes before editing.
6. **Delegate.** Follow `references/delegation-playbook.md`: which step goes to which skill or subagent, the brief template, and the limits. Core rules: read-only fan-out is fine by default; any subagent that writes needs the user's yes, one writer per file set, and a brief that includes the context's rules and none of another context's material.
7. **Build.** One slice at a time with its test. Use the installed test-first skill for mechanics when the repo has tests; use `backend-testing` when the context needs team conventions.
8. **Verify.** Run tests, then an independent review (a reviewer subagent or `backend-code-review`), then check every subagent claim against the diff yourself. Subagent output is a lead, not proof.
9. **Hand off.** Job: deploy checklist and rollback via `backend-deployment`, confirmation before anything leaves the machine. Internship: PR description, plus the supervisor update only if asked. Both: offer a resume note (ticket, done, next step, open questions) saved to the context's vault folder on approval.

## Adaptation rules
- The gates come from the context's rules in the profile, never from this file; a new context works by adding its rules there.
- Tiny ticket (one file, obvious test): compress steps 4-8 to "change, test, summarize"; steps 1, 3 and 9 still run.
- Same step, two candidates (my-skill and installed): pick the my-skill one when context rules matter (safety, supervisor, vault), the installed one for generic mechanics. Never run both.

## Output
Follow the profile's Output style. Per step, report one line of result; show the plan and the final diff summary in full, nothing else unless asked.

## Rules and constraints
- Never mix contexts: no job code, config, data or names in internship work or in any subagent brief for it, and the reverse.
- Do not spawn subagents for small tasks, or to avoid reading code you need to understand yourself.
- Subagent write access, commits, pushes, and sending messages always need the user's explicit yes.
- Never claim "done" without tests run and the diff checked by you.
- No secrets, internal URLs, or customer data in briefs, notes, or the vault.

## Quality checklist
- [ ] Context and its gates were read from the profile, not assumed.
- [ ] Scope and acceptance criteria were agreed before editing.
- [ ] Every subagent had a brief with context rules, scope, and a stop condition.
- [ ] Subagent claims were checked against the diff.
- [ ] Hand-off matches the context (rollback for job, PR and supervisor notes for internship).

## Lessons learned

Record improvements after real usage (maintained via `continuous-improvement`). Format:

- `<date>` — `<what happened>` → `<change made to this SKILL.md>`

(empty — entries appear after real usage)
