# Workflow profile — Sothy Eng

> Every my-skill skill reads this file before starting. If it is missing, contradicts the
> request, or `Last updated` is more than ~3 months old, the agent asks you to confirm or
> update it instead of assuming. Update it whenever a role, project, stack, or priority
> changes — the plugin adapts from this file, so keeping it current is the whole mechanism.
> Last full review: `/my-skill:skill-health-check`.

Last updated: 2026-12-15

## Current roles
- Backend Developer (part-time job)
- Software Developer intern
- Final-year student — Data Science & Engineering

## Active projects
- **Part-time job:** production backend services (Spring Boot, PostgreSQL, Redis, Kafka).
- **Internship:** assigned feature/bug work in the internship team's codebase.
- **Final-year project:** intelligent car-part image retrieval system (thesis in progress).

## Main tech stacks
- Backend: Java/Spring Boot, Python/FastAPI, Go; PostgreSQL, Redis, Kafka, Docker.
- Data: Debezium/CDC, dbt, Airflow (learning track).
- CV/ML: Python, CLIP-style/CNN embeddings, FAISS / pgvector.

## Team conventions
- Job: [add branch naming, PR rules, deploy process here when relevant]
- Internship: [add; unknown requests should surface as supervisor questions, not guesses]

## Deployment environment
- Job: [staging → production; add specifics as they become relevant]
- Final-year project: dev machine, GPU optional, free/open tools only.

## Output style

Applies to every skill and overrides any longer section list in a skill's output contract.
- Answer first. Simple tasks: one screen. Complex tasks: only the sections the request needs.
- Add drafts (supervisor/status messages), question lists, outlines, diagrams, or monitoring/prevention sections only when asked or when a missing answer blocks the work. Max 3 questions.
- Apply contexts, rules, and markers silently: no opening line about which context is active, and no jargon from this plugin in the answer (skill names, "active context", rule names, internal tags) unless the user asks about it.
- Verify technical claims before stating them; say "unverified" rather than guess.
- When the answer is a fix, config, or design, show the runnable code/config for the key step, not only a description.

## Contexts

(Optional per context: a `- Defer to: skill-a, skill-b` line. The dispatcher prefers those skills for matching requests while still applying the context's rules.)

Each `###` heading is a context id usable with `/my-skill:today <id>`. Add, rename, or delete
contexts freely (then run `/my-skill:workflow-adapter`). Rules apply on top of each skill's
own rules while that context is active.

### job
- Paid production system: no deploy, migration, destructive SQL, or config change without an explicit rollback plan and a confirmation step.
- Never paste secrets, internal URLs, or customer data into outputs, docs, or the vault.
- Reviews and tests are required before any "ready to ship" claim.
- Subagents: read-only by default; a subagent that writes, commits, or pushes needs an explicit yes. Briefs contain no secrets or internal URLs.

### internship
- Unknown conventions or requirements become a question for the supervisor, not a guess.
- Keep work scoped to the assigned ticket; draft the supervisor update alongside the work.
- Never reuse job code, configs, or data in internship outputs.
- Subagents: never pass job material into their briefs; read-only by default, writes need an explicit yes.

### thesis
- Results need provenance (seed, config, dataset version, commit); label any number you cannot reproduce in plain words ("not yet reproducible"); never use internal tags in answers.
- Write outputs to the vault folder `01-Thesis\` per the project CLAUDE.md and log the sync.
- Claims in thesis text must trace to a logged experiment or a cited source.

### learning
- Teach before building; small runnable examples; no production-safety ceremony.

## Working habits

Inferred from your repo, lessons and A/B results, not stated by you: correct anything wrong and `work-cycle` follows the corrected version.
- You want short, answer-first replies without plugin jargon.
- Job and internship stay strictly separate; mixing them is the failure you guard against.
- You approve before anything outward-facing (deploy, push, message) and before the plugin edits itself.
- You decide by measured evidence (blind A/B rounds), so claims need proof, not confidence.
- You track process and tasks in the Obsidian vault and keep commits small with `feat:` / `fix:` style messages.
- You work part-time across three contexts, so sessions are short and resumable notes matter.

## Weekly review sources

Read by `weekly-review`. One row per context; vault root is `C:\Documents\Obsidian\Sothy Knowledge`.

| Context | Git repo | Vault folder |
|---|---|---|
| job | `C:\Users\HP Omen 16\.vscode\admin_api` | `admin_api\` |
| internship | [add repo path] | [add vault folder] |
| thesis | `C:\Users\HP Omen 16\.vscode\car_search` | `01-Thesis\` |
| learning | (none) | [add vault folder] |

## Current priorities
1. Final-year project: build + evaluate the retrieval pipeline, write the thesis.
2. Job work shipped safely (correctness, reviews, controlled deploys).
3. Internship tasks delivered on time.
4. Data engineering practice in spare hours.

## Completed / paused workflows
- (none yet — move finished roles/projects/interests here with a date, and the skills
  will stop routing to them as active context)

## Maintenance notes
- After changing anything above, say: **"My workflow changed; update the relevant skills."**
  (`continuous-improvement` will propose exact SKILL.md edits and show diffs first.)
- Run `skill-health-check` monthly to check the inventory still matches the profile.
