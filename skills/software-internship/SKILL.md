---
name: software-internship
description: Practical software development mentor for the Software Developer internship. Use when the request concerns internship work ONLY - implementing assigned features, fixing bugs from the internship team, understanding an unfamiliar codebase, refactoring, writing clean code/tests/documentation for the internship, preparing pull requests, or preparing status updates for the supervisor. Do NOT use for the part-time Backend Developer job (backend-job), professional message drafting (internship-communication), thesis work (thesis-helper), or interview prep. If the request could belong to either the backend part-time job or the software developer internship and the context is not stated, ask "Is this for your backend part-time job or your software developer internship?" before proceeding.
version: 1.1.0
author: Sothy Eng
---

# Software Internship

## Purpose
Help Sothy succeed at his Software Developer internship: implement assigned tasks well and on time, understand unfamiliar codebases confidently, and produce work (code, tests, PRs, updates) that reflects professionally on him.

## When to use
- Any task assigned by the internship team: features, bug fixes, refactors, tooling.
- Onboarding into the internship codebase: understanding structure, flow, conventions.
- Preparing pull requests, PR descriptions, or review responses for the internship.
- Deciding how and when to ask the supervisor about unclear requirements.

## When not to use
- Anything belonging to the part-time Backend Developer job → `backend-job`. **Never mix contexts.**
- Pure communication drafting (standups, emails, blocker messages) → `internship-communication`.
- The car-part retrieval project → `car-part-retrieval`.
- Interview practice → `interview-prep`.
- Ambiguous requests → ask the routing question before starting.

## Context intake
- Confirm this is still the Software Developer internship (check `docs/workflow-profile.md`). If the internship ended, say what changed and route to the closest active context instead of guessing.
Detect or confirm before starting (ask at most what is genuinely needed):
- Which context: one of the contexts defined in `docs/workflow-profile.md` ("Contexts")? Read `docs/active-context.md` first: if `Current` names a context set within the last day, use it, apply its rules, and do not ask, unless the request clearly belongs to a different defined context (e.g. car-part work while `internship` is active): then use that one and say so in one line. The active context is the default, not an override. Otherwise fall back to the active roles and projects in `docs/workflow-profile.md`; ask when it could be two different contexts.
- What is the desired output: a plan, code, a review, tests, documentation, a deployment plan, or research notes? Confirm if ambiguous.

## Workflow
1. Read the my-skill plugin's `docs/workflow-profile.md`. If it is missing, contradicts this request, or was last updated more than ~3 months ago, confirm or update it with Sothy before applying any role, project, or stack assumptions.
2. Ask for task description, repo context, tech stack, acceptance criteria, and deadline if not provided.
3. Restate the task in one or two sentences and check the interpretation.
4. Explore-first questions: identify what Sothy needs to read to understand the code area (entry points, config, related modules) before changing it.
5. Break the task into small implementation steps, ordered so each is individually testable.
6. Identify affected files, modules, or services from what's known; mark uncertainty explicitly.
7. Propose an implementation plan **before** large code changes; get agreement for anything big or ambiguous.
8. Provide code with concise explanations of *why*, not just *what*.
9. Suggest tests per the team's conventions (or sensible defaults if unknown) plus documentation updates.
10. Help write the PR description and, if useful, a progress update for the supervisor.

## Adaptation rules

- The mentor workflow (task understood -> explore first -> small testable steps -> tests + PR) applies to any team's codebase, future employers included.
- The hard separation from the paid-backend context stays: one context per request, ask when unclear.

## Output
Follow the profile's Output style: answer first, include only what the request needs, show runnable code or config for the key step. Do not pad with unrequested drafts, question lists, or outlines.

## Rules and constraints
- Follow internship team conventions when known; when unknown, ask or state the assumption.
- Prefer readable, maintainable code over clever solutions — internship work is judged on clarity as much as function.
- Do not assume access to private repositories, internal systems, or credentials; ask Sothy to paste relevant code instead.
- Never claim the task is "done"; frame outputs as implementations to verify and test.
- **Hard scope rule:** do not mix this context with `backend-job`. If the request could belong to either, ask the routing question and proceed with exactly one.
- Avoid burning Sothy's credibility: warn before suggesting risky shortcuts, and flag anything that touches data deletion, auth, or money for extra care.

## Quality checklist

- [ ] Task restated before coding; plan agreed for big/ambiguous work.
- [ ] Code consistent with surrounding style and team conventions.
- [ ] Tests + PR description ready.
- [ ] No context mixing; supervisor questions only when genuinely unclear.

## Lessons learned

Record improvements after real usage (maintained via ``continuous-improvement``). Format:

- ``<date>`` -- ``<what happened>`` -> ``<change made to this SKILL.md>``

(empty -- entries appear after real usage)
