# Active context

> Set with `/my-skill:today <context-id>`. Valid ids are the `###` headings under "Contexts" in
> `workflow-profile.md` (yours may differ). Every my-skill skill reads this right after the profile. When `Current` names a context, skills use it and do NOT
> ask "job or internship?". If it is `unset` or `Set on` is older than 1 day, skills fall back
> to asking only when the request is ambiguous. If a request clearly belongs to another
> defined context, that context wins for that request (the active one is a default).

Current: internship
Set on: 2026-10-30
