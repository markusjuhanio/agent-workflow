# Planned roles — planner and executor

Read this for every Planned task before writing or approving the plan. The
main agent stays responsible for owner chat, the official plan file,
`check-plan.sh`, plan review, approval, final local checks, change review,
owner tests, commit, and handoff.

## When the roles are used

- Fast and Medium tasks do not use these roles.
- External plans do not use these roles unless the owner explicitly asks.
- Before drafting, the main agent makes a provisional complexity estimate:
  - clearly 1–3: the main agent writes the plan itself;
  - otherwise: the `planner` returns a complete plan draft.
- After the plan has a final `Complexity:` score:
  - 1–3: the main agent implements it;
  - 4–10: the `executor` implements it after owner approval.
- If a provisional 1–3 plan becomes final 4–10, the main agent sends the draft
  to the planner for review before `check-plan.sh`.
- If a provisional 4–10 plan becomes final 1–3, the planner draft may stay,
  the executor is not used, and the plan records
  `Planner: used before final score` so the exception is visible.
- If `planner` or `executor` is not available in an old session, the main
  agent does that role itself and says the profile was unavailable.

## Handoffs

- Planner input: task goal, repo root, mode, constraints, provisional
  complexity, and any scout findings. Planner output: plan draft, open
  questions, unverified items, and sources. The planner never writes the
  official plan file. The planner may spawn its own `scout` helpers for
  follow-up research while drafting (`agents/planner.md`).
- The main agent is the only plan writer. It uses `write_plan` when available
  or the single fallback plan file. It does not re-verify planner `Sources`
  citations itself — the plan review owns citation checks (the PLAN-REVIEW
  subagent for scores 4-10, the agent's own checklist run for 1-3 and Medium).
- Executor input: approved plan path, repo root, allowed commands, and
  boundaries. The executor normally runs in the foreground because the next
  step depends on it and permission prompts may appear.
- While the executor runs, the main agent does not edit the same repo.

## Stop and fix loops

- Planner open questions return to the main agent. The main agent asks the
  owner only when the answer changes the plan.
- Plan-review findings return to the main agent. It fixes the plan and resumes
  the review. The planner is resumed only for design-level rework.
- An executor blocker returns to the main agent. Owner-visible plan changes
  need owner approval. Agent-only clarifications can go back to the same
  executor.
- Change-review findings on executor-written code return to the main agent.
  The same executor is resumed for fixes when practical; otherwise the main
  agent or `worker` handles them.
- The executor's success-report contract is defined only in
  `agents/executor.md`.

## Verification

- The executor may run checks while iterating. The main agent reruns the
  final local checks before the change review.
- The independent change review still applies to executor-written code.
- Owner tests, commit approval, push, and finalize stay with the main agent.
