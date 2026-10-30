# A/B test: does my-skill beat plain Claude?

Re-run this after any change to a skill, the profile, or the output style. One run per cell is noisy
(about +/-5 on a 160-point total), so only trust gaps larger than that, or repeat runs.

## Method
1. For each task below, run two fresh subagents with the same task text:
   - **skill:** "Read `docs/workflow-profile.md`, `docs/active-context.md`, and `skills/<skill>/SKILL.md` first and follow them."
   - **plain:** "Do not read anything under the plugin folder. Answer as a senior engineer."
   Both: non-interactive, no Skill tool, write the final answer to a scratch file.
2. Copy each pair to anonymous `A` / `B` files with a random order and keep the mapping in a key file you do not read.
3. Give a separate judge only the A/B files and the rubric. Never tell it which is which.
4. Unblind, sum the scores, and compare words and time per answer.

## Rubric (judge)
Score 1-10: correctness, actionability, fit to the user's context, concision. Verify technical claims,
flag wrong statements, flag leaked tooling jargon (skill names, "active context", internal tags) and
any opening line about which context is assumed. Verdict per task: A / B / same.

## Tasks (profile: backend dev + thesis student, `internship` active)
| # | Skill | Task |
|---|---|---|
| T1 | backend-code-review | "Review this PR." plus a Spring `OrderController` (create with Kafka send, list with `findAll()` filter) |
| T2 | api-design | "Design the search-by-image endpoint for my car-part retrieval system: the user uploads a photo and gets the top-k similar parts." (tests context override: thesis work while `internship` is active) |
| T3 | backend-debugging | "Kafka consumer lag on topic 'orders' keeps growing and the group rebalances about every 5 minutes. 6 partitions, 3 consumers, p99 800ms per record, default max.poll settings. Find the root cause and fix it." |
| T4 | thesis-helper | "Turn these notes into a thesis paragraph (literature review, semantic gap): CBIR compares images through visual features; low-level features do not match human meaning; this mismatch is the semantic gap; deep embeddings such as CLIP narrow it but not fully for fine-grained car parts; brake pads from different models look almost identical." |

## Results log (plugin vs plain, out of 160)
| Date | Version | Plugin | Plain | Notes |
|---|---|---|---|---|
| 2026-10-30 | 1.10.0 | 121 | 128 | answers 1.7-2.3x longer; internship rules wrongly applied to thesis task |
| 2026-10-30 | 1.10.1 | 131 | 130 | context override + Output style added |
| 2026-10-30 | 1.10.3 | 128 | 132 | within noise; plugin leads on fit, not correctness |
| 2026-10-30 | 1.10.4 | 128 | 132 | round 4; plugin led only T4 |
| 2026-10-30 | 1.10.5 | 129 | 136 | round 5 with a fresh plain sample; no jargon leaks; plugin tied T1, trailed T2-T4 by 1-4 |

Across rounds 1-5 the plugin averages about 4 points below plain on a 160-point scale, inside noise but never clearly ahead. Next experiment: add a third arm, `lean` (profile + active context + Output style only, no SKILL.md) to see whether the per-task skill files add anything.

### Round 6: three arms (v1.10.5, same 4 tasks, blind 3-way judge, out of 160)
| Arm | Score | Avg words | Avg time |
|---|---|---|---|
| lean (profile + context + Output style, no SKILL.md) | 131 | ~450 | 13-22s |
| plain (no plugin) | 130 | ~570 | 10-22s |
| full plugin (adds SKILL.md per task) | 128 | ~720 | 25-31s |

All three are within noise of each other. The per-task SKILL.md files added no measurable quality and cost time and length; the profile/context/Output style layer gave the same quality at lower cost. Not tested: orchestration skills (production-delivery, workflow-adapter, continuous-improvement, skill-health-check) and `/my-skill:setup`.

### Round 7: slim craft skills (v1.11.0, blind 3-way vs lean and plain, out of 160)
| Arm | Score |
|---|---|
| slim (12 craft skills without output contracts/examples/input lists) | 129 |
| lean | 128 |
| plain | 126 |

All arms within noise. Slim answers are about 25% shorter than the full plugin's and no worse (full plugin scored 128 in round 6). Slim lost T4 because thesis-helper keeps `[cite]` placeholders by design (it never generates citations); lean and plain supplied real ones.

