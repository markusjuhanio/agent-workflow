---
name: explain-agent
description: >-
  Explain this agent setup (`~/agent-workflow`) to someone who has never seen it. Report only; a
  document only when the owner asks. Triggers: "explain agent", "esittele agentti".
---
# Explain Agent

Paths: per `~/agent-workflow/workflow.md` ROOTS (`$PROJ`, `$SCRATCH`, KIs, work log, reports, owner docs).

Read first: `~/agent-workflow/global-rules.md`, `~/agent-workflow/workflow.md`, `~/agent-workflow/planned-mode.md`, `~/agent-workflow/medium-mode.md`, `~/agent-workflow/delegate.md`, `~/agent-workflow/handoff.md`, `~/agent-workflow/agents/`, every `~/agent-workflow/skills/*/SKILL.md`, `~/agent-workflow/scripts/`, the hook config (`~/.config/devin/config.json` → `hooks`; `.devin/hooks.v1.json` in the code repo when present) and `~/agent-workflow/agent-template/`. Describe only what those files say; not found → "unknown". Never show secrets or identifiers; use placeholders like `<org-id>`.

Language: Match the trigger language (if triggered in Finnish, write the explanation in Finnish following the finnish-lang skill while keeping code identifiers, file paths, and technical terms in English).

Chat output, plain language per OWNER-CHAT, max ~35 lines:
- the problem it solves
- the parts and what each does (one line each)
- the life of a Planned task as a line of arrows; how Direct and Fast differ
- what the owner sees and decides
- the safety rails and what enforces each
- which model is used for what, per the files read — none states it → "unknown"
- known limits
- summary, always last: 2–3 short plain sentences — what the setup is in one breath and the single most important thing to remember

Document only on owner request: write `$SCRATCH/reports/explain-agent.md` and link it per LINKS.
