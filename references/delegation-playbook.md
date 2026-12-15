# Delegation playbook

Read by `work-cycle` step 6. Not auto-loaded.

## Which worker for which step

| Step | Use | Notes |
|---|---|---|
| Find where something lives | `Explore` or `caveman:cavecrew-investigator` subagent, read-only | Fan out one per independent area, max 3 at once |
| Plan a large change | `Plan` subagent, or installed `agent-skills:planning-and-task-breakdown` | Plan stays with you; the worker only drafts |
| Context-sensitive craft (job safety, supervisor rules) | my-skill: `backend-job`, `software-internship`, `api-design`, `backend-debugging`, `backend-deployment` | Do this yourself, not via subagent |
| Test-first mechanics | installed `pstack:tdd` or `agent-skills:test-driven-development` | Use `backend-testing` when team conventions matter |
| Small mechanical edit, 1-2 files | `caveman:cavecrew-builder` subagent | Needs the user's yes to write |
| Independent review | `agent-skills:code-reviewer` / `caveman:cavecrew-reviewer` subagent, or `backend-code-review` | Review before the user sees it |
| Security pass | `agent-skills:security-auditor` subagent | For auth, input handling, data access changes |
| Debugging an unknown cause | `backend-debugging`, or installed `agent-skills:debugging-and-error-recovery` | One investigator at a time; parallel guesses hide the cause |

If an installed skill or agent named here is not available in the session, do the step yourself with the my-skill equivalent.

## Delegate or not

Delegate when the work is read-heavy, independent of the other pieces, and the result is a short report. Do it yourself when it needs the whole ticket in your head, touches the same files as another step, or is under about five tool calls.

## Brief template

A subagent starts with no memory, so the brief must stand alone:

1. Goal in one sentence, and why it matters to the ticket.
2. Scope: exact paths or area; what is out of bounds.
3. Context rules to obey (copy the active context's rules from the profile).
4. Mode: read-only, or write access granted by the user for these files only.
5. Stop condition and report format: for example, "file:line list, under 150 words, say what you could not confirm."

Never include material from the other context, secrets, or customer data.

## Limits

- At most 3 subagents at once; one writer per file set; writers never share files.
- A writer works in its own branch or worktree when the repo allows, and does not commit or push.
- Read each report as a lead: confirm every claimed file, line, and test result yourself before relying on it.
- If two reports disagree, resolve it by reading the code, not by choosing the more confident one.
