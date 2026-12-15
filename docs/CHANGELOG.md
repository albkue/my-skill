# my-skill changelog

All documented plugin changes. Newest first. Format: version — date — Added / Changed / Removed / Breaking changes / Migration notes.

## [Unreleased]

(none — ready for next change)

## 1.14.0 — 2026-12-15

**Added**
- `work-cycle` skill and `/my-skill:work` command: one cycle for every job or internship ticket (context, resume check, intake, understand, plan, delegate, build, verify, hand off). The active context's rules set the gates, so job and internship share one workflow instead of two.
- `references/delegation-playbook.md`: which my-skill skill, installed skill or subagent handles each step, a standalone brief template, and limits (read-only by default, max 3 subagents, one writer per file set, claims verified against the diff).
- "Working habits" section in the profile (inferred from repo evidence; marked for correction) and subagent rules in the `job` and `internship` contexts.

## 1.13.0 — 2026-12-15

**Added**
- `claim-ledger` skill and `/my-skill:claims` command: a thesis claim ledger (`<vault>\claims.md`) with one row per claim or number, its evidence (run, commit, seed, dataset version, or citation) and status. Audit mode finds orphan, stale, mismatched and unverified claims in a chapter; defense mode turns verified rows into examiner questions and flags gaps. Never marks a row verified without checking evidence in-session; writes only on approval.
- Trigger evals for `claim-ledger`.

## 1.12.0 — 2026-12-15

**Added**
- `weekly-review` skill and `/my-skill:weekly` command: reads git history and vault notes per context, reports shipped / in progress / stalled with commit or note evidence, ranks at most 3 priorities per context for next week. Read-only; vault note written only on approval.
- "Weekly review sources" section in `docs/workflow-profile.md` (and the example): context to repo to vault folder.
- Trigger evals for `weekly-review`.

**Changed**
- Profile `Last updated` refreshed to 2026-12-15; `docs/active-context.md` reset to `unset` (the October `internship` value was stale).
- `AGENTS.md` counts fixed (21 skills, 13 commands) and the leaked `[REP]` tag removed from the routing index.

**Migration notes**: fill the `[add ...]` rows in "Weekly review sources" (internship repo, vault folders) before the first `/my-skill:weekly`.

## 1.11.0 — 2026-10-30

**Changed**
- 12 craft/persona skills slimmed (api-design, backend-code-review, backend-debugging, backend-deployment, backend-testing, backend-job, documentation, observability, data-engineering, software-internship, car-part-retrieval, thesis-helper): removed the long Output contract, Examples and Inputs-needed sections (about 20% fewer words overall) and replaced the contract with a one-line Output rule that defers to the profile's Output style. Workflows, checklists, rules and adaptation rules are unchanged. Each slimmed skill's minor version bumped.
- Evidence: six blind A/B rounds. Per-task skill files added no measurable quality over the profile-only `lean` arm or plain Claude (all within noise); slimmed skills scored 129 vs lean 128 vs plain 126 in round 7 with answers about 25% shorter than the full plugin.

**Not changed**: orchestration skills (production-delivery, workflow-adapter, continuous-improvement, skill-health-check, applied-ai-delivery) and interview-prep, learning-roadmap, internship-communication were not part of the test.

## 1.10.5 — 2026-10-30

**Added**
- `evals/ab.md` — the reusable blind A/B method (plugin vs plain Claude): 4 tasks, rubric, anonymize-and-judge procedure, and a results log.
- Six real lessons in `docs/lessons-learned.md`, taken from the A/B rounds.

**Changed**
- Output style: show runnable code/config for the key step of a fix or design (round 4: the plugin's T2 answer had no code, the plain one did).

## 1.10.4 — 2026-10-30

**Changed** (round 4, 4 tasks, blind judge: plugin 128 vs plain 132; plugin won T4, trailed by 1-2 points on T1-T3)
- `backend-code-review` hand-off is now a plain-words one-line offer; the old text made the answer say "route the fixes through the testing or implementation skills" (the only jargon leak in round 4).

**Test summary across 4 rounds** (plugin vs plain, out of 160): 121 vs 128 -> 131 vs 130 -> (T2 only) 7.5 vs 8.0 -> 128 vs 132. Results sit within single-run noise (about +/-5); no reliable quality advantage was measured. Plugin answers cost about 25-50% more time and 1.0-1.4x the words. The measured benefit is fit to context (internship framing, thesis reproducibility fields, pgvector instead of Qdrant), not raw correctness.

## 1.10.3 — 2026-10-30

**Changed** (from round 3: T2 re-run with 1.10.2, judged blind against plain: plain 8.0 vs plugin 7.5)
- The internal tag `[REP]` kept leaking into answers because the thesis rule itself named it. The rule now says to label unreproducible numbers in plain words; the Output style no longer lists the tag.
- `api-design` pipeline-flow rule capped at a compact numbered list; the 1.10.2 version made the T2 answer 1082 words (plain: 625).

**Known**: T2 still ties or trails plain on concision; fit and thesis reproducibility fields are where the plugin leads.

## 1.10.2 — 2026-10-30

**Changed** (from round 2 of the blind A/B test)
- `api-design`: an endpoint that fronts a pipeline (search/inference/async) must also design the flow behind the contract (steps, dedupe, version pinning, freshness). Round 2 lost T2 because it returned a contract with no retrieval flow.
- Output style: context, rules and markers are applied silently; no opening "context assumed" line and no plugin jargon (`[REP]`, "thesis rules") in answers. Round 2 still leaked these in 3 of 4 answers.

**Test results** (4 tasks, plain vs plugin, blind judge, max 40 per task)
- Before 1.10.1: plugin 121 vs plain 128; plugin answers 1.7-2.3x longer.
- After 1.10.1: plugin 131 vs plain 130; plugin answers 1.0-1.2x longer. Plugin won T1 and T3, tied T4, lost T2.

## 1.10.1 — 2026-10-30

**Changed** (from a blind A/B test: 4 tasks, with vs without the plugin, scored by a separate judge)
- Active context is now a default, not an override: a request that clearly belongs to another defined context uses that one (the test applied `internship` rules to thesis-project work and lost).
- New "Output style" section in the workflow profile (every skill reads it): answer first, no unrequested drafts/question lists/outlines, max 3 questions, never mention skills or plugin internals, verify claims. The plugin's answers averaged 1.7-2.3x the words of the plain answers and scored 5.5/10 on concision vs 8.75.
- Validator requires the Output style section.

## 1.10.0 — 2026-10-30

**Added**
- Transition playbook in `workflow-adapter`: on a job/role change it builds a capability map for the new role, matches each capability to an existing my-skill skill, an installed non-my-skill skill, or a gap, and produces ONE approval-gated proposal (profile diff, new context with rules, `Defer to` list, at most 2-3 new skills drafted from the template only for real gaps, demote/retire candidates from the usage log).
- Optional `- Defer to: <skills>` line per context in the profile; the `/my-skill` dispatcher (Step 3b) routes matching requests to those installed skills while still applying the context's rules.
- `evals/transitions.json` — 4 role-change scenarios (internship to data engineer, data analyst move, thesis done, stack change) with expected profile changes, reuse, new skills, and retirements; validated for structure and skill names.

**Changed**
- `workflow-adapter` may now create NEW skill folders during an approved transition (it still never edits existing skills; that stays with `continuous-improvement`).
- Validator checks the playbook exists and the scenario file is well-formed.

**Migration notes**
- No action needed. Say "my job changed to X" and `workflow-adapter` runs the playbook. The scenarios are for manual live testing; nothing runs them automatically.

## 1.9.0 — 2026-10-30

**Added**
- `/my-skill:setup` — interviews a new user and generates their `docs/workflow-profile.md` (roles, projects, contexts, per-context safety rules).
- `docs/workflow-profile.example.md` — neutral template for anyone adopting the plugin.
- "Contexts" section in the workflow profile: contexts and their rules are now data, so users define their own.

**Changed**
- `/my-skill:today` accepts any context id defined in the profile (was a fixed list of four); per-context rules moved from `active-context.md` into the profile.
- 15 skills' context-intake line and the `/my-skill` dispatcher menu read contexts from the profile instead of naming job/internship/thesis.
- Validator checks `Current` against the profile's defined context ids.

**Migration notes**
- Existing profile keeps working; its four contexts (`job`, `internship`, `thesis`, `learning`) carried over unchanged.
- Persona skills (`backend-job`, `software-internship`, `car-part-retrieval`, etc.) still name the original author's situation; see `docs/CUSTOMIZATION.md` section 2.

## 1.8.0 — 2026-10-30

**Added**
- `docs/active-context.md` + `/my-skill:today <job|internship|thesis|learning>` — one switch for the day's context. Skills read it right after the workflow profile, skip the "job or internship?" question when it is set (within a day), and apply per-context rules (job: rollback plan and confirmation before prod changes; internship: supervisor questions, no job code; thesis: provenance and vault sync).
- `hooks/hooks.json` + `scripts/log_skill.py` — PostToolUse hook on the Skill tool appends `date — skill — context` to `docs/usage-log.md` (git-ignored, local). `continuous-improvement` and `skill-health-check` read it to find unused and over-used skills with data.
- Validator checks for the active-context file, hook wiring, and that `backend-job` / `software-internship` consult it.

**Changed**
- 15 skills' context-intake line, `backend-job`, `software-internship`, `applied-ai-delivery`, `production-delivery`, `workflow-adapter`, `my-skill` dispatcher and `AGENTS.md` routing rule now consult the active context before asking.

**Migration notes**
- Run `/my-skill:today <context>` at the start of a work block. Left `unset` or stale, behavior is identical to 1.7.0.
- The hook needs Python on PATH. If it is missing the hook fails silently; skills are unaffected.

## 1.7.0 — 2026-10-30

**Added**
- `scripts/validate.py` — stdlib-only plugin validator: frontmatter (name == folder, 1024-char description limit, "Do NOT use" boundary), profile-first rule, command targets, AGENTS.md routing coverage and version sync, CHANGELOG/manifest version sync, relative links, eval coverage.
- `evals/triggers.json` — 3 "should trigger" + 2 "should not trigger (routes to X)" prompts for every skill (100 prompts), validated for coverage and valid routing targets.
- `.github/workflows/validate.yml` — runs the validator on push and PR.

**Changed**
- PR template and CONTRIBUTING now require `python scripts/validate.py` to pass and new skills to add eval prompts.
- ROADMAP: automated validation and eval set moved from Later to done.

## 1.6.0 — 2026-10-26

**Added**
- Cross-agent support: root `AGENTS.md` (AGENTS.md-convention entry point — OpenAI Codex,
  Gemini CLI, Cursor, Zed, OpenCode, others) with the profile-first rule, a
  trigger → skill routing index for all 20 skills, and the improvement-loop rules.
- README "Works with any agent" section; INSTALLATION.md per-agent usage section.

**Fixed**
- AGENTS.md routing index verified against on-disk skills (20/20 targets exist; no dangling references).

### Added
- Credits, license, contribution guide, roadmap, and sharing documentation:
  `docs/CREDITS.md`, `docs/ROADMAP.md`, root `CONTRIBUTING.md` (moved from `docs/`),
  README badges + Author / Credits / Contributing / Roadmap / License sections,
  GitHub links (`github.com/albkue`).

## 1.5.0 — 2026-10-26

**Added**
- `skills/workflow-adapter/SKILL.md` — reconciles drift between `docs/workflow-profile.md` and the user's actual current work; updates the profile only via an approved diff. Command: `/my-skill:workflow-adapter`.
- `skills/applied-ai-delivery/SKILL.md` — takes an ML/CV experiment to a delivered, defensible artifact with evaluation hygiene and provenance tracking (`[REP]` markers). Command: `/my-skill:applied-ai-delivery`.
- `skills/production-delivery/SKILL.md` — idea-to-verified-production orchestrator: phase map, delegated craft skills, user gates at Design/Plan/Ship, +1h/+24h/+48h validation, closure retro.
- `templates/SKILL-template.md` — 12-section scaffold for new skills (referenced by README + CONTRIBUTING).
- `templates/example-template.md` — worked-example capture template for `examples/`.
- Quality-scoring rubric in `skill-health-check`: four sub-criteria (description specificity, workflow measurability, contract testability, adaptation breadth), 0–10 per skill.

**Changed**
- `commands/product-to-production.md` now routes through the `production-delivery` orchestrator instead of an inline lifecycle.
- README gained "What makes my_skill different" positioning section and differentiated use-case examples.
- Plugin manifest version → 1.5.0; description updated with new skills.

## 1.4.0 — 2026-10-26

**Changed**
- **Plugin renamed `thy-skill` → `my-skill`** (manifest `name`, README, all docs, skill workflow step 1, self-referencing skill descriptions).
- Menu command renamed: `commands/thy-skill.md` → `commands/my-skill.md` (same routing behavior).

**Removed** — none (all skills, references, examples unchanged).

**Breaking changes**
- The command namespace changes: `/thy-skill:<command>` no longer resolves after updating. Use `/my-skill:<command>`.

**Migration notes**
- After updating, restart Claude Code and re-run any command with the new namespace (e.g., `/my-skill:my-skill`, `/my-skill:skill-health-check`).
- If you had notes/macros pointing at `/thy-skill:...`, update them to `/my-skill:...`.

## 1.3.0 — 2026-10-26

**Added**
- Skill docs suite: `docs/INSTALLATION.md` (local `--plugin-dir`, plugins-directory, and GitHub-marketplace installs; verification, per-skill smoke tests, update/uninstall, error table).
- `docs/CUSTOMIZATION.md` (repoint the plugin to another user's workflow: profile editing, context-skill repointing/removal, description routing, safe renames, team conventions).
- `docs/CONTRIBUTING.md` (12-section skill standard, naming/description rules, review checklist, local testing procedure).
- `LICENSE` — MIT, copyright 2026 Sothy Eng.
- `.github/PULL_REQUEST_TEMPLATE.md`.

**Changed**
- `README.md` rewritten for sharing: generic intro, three installation methods, marketplace notes, update/uninstall, troubleshooting table, license/author, links to all docs.
- `.claude-plugin/plugin.json` version → 1.3.0.

**Removed** — none.

**Breaking changes** — none.

**Migration notes** — none; all existing skills, commands, and references unchanged.

## 1.2.0 — 2026-10-26
- New skill `continuous-improvement`: feedback → SKILL.md edits loop with before/after diffs, changelog, and lessons tracking.
- New skill `skill-health-check`: read-only inventory audit (overlap, vague triggers, profile mismatch) with ranked merge/split/rename/archive recommendations.
- New `docs/workflow-profile.md`: single source of truth for current roles, projects, stacks, priorities; all skills read it first and ask when stale — plugin degrades gracefully as Sothy's situation changes.
- Restructured all skills to a common adaptive structure: Purpose / When to use / When not to use / Context intake / Workflow / Adaptation rules / Inputs needed / Output contract / Rules and constraints / Quality checklist / Lessons learned / Examples. Existing content preserved; `Required inputs` → `Inputs needed`, `Output format` → `Output contract`.
- Role-tied skills (`backend-job`, `software-internship`, `internship-communication`, `interview-prep`, `thesis-helper`, `car-part-retrieval`) gained graceful-degradation wording: confirm context against the profile, redirect when it changed.
- New commands: `continuous-improvement`, `skill-health-check`.

## 1.1.0 — 2026-10-26
- New skills `observability` (day-2 metrics/alerts/SLOs/runbooks) and `documentation` (code-grounded READMEs/ADRs/API docs).
- New commands `backend-review`, `computer-vision`, `research`, `product-to-production` (full lifecycle orchestrator).
- Post-launch validation checkpoint (+1h/+24h/+48h) added to `backend-deployment`; fix→test/implement handoff added to `backend-debugging` and `backend-code-review`.
- `plugin.json`: removed non-manifest `references` key.

## 1.0.0
- Initial version: 13 skills across the four core contexts (backend job, internship, car-part retrieval thesis/data engineering, plus `api-design`/`learning-roadmap`/`interview-prep`), dispatcher command, references, examples.
