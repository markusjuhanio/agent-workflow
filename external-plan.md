# External plan — executing a plan written outside this workflow

Read this when the owner hands over a plan produced by another tool or session (e.g. a plan written by another agent via the Antigravity CLI). Signal: the prompt names a plan file path or pastes plan content ("execute this plan", "implement `<path>`"). The rest of the pipeline is `~/agent-workflow/workflow.md` unchanged.

- Locate the plan: a path in the prompt → read it there; pasted content → save it verbatim to `$SCRATCH/plans/<slug>.md` and use that path. Never rewrite the owner's plan.
- Treat the handoff as plan approval — the owner already reviewed it externally. Skip plan authoring, `check-plan.sh` (it enforces this workflow's plan format; an external plan may not match — note a format mismatch in one line, don't block on it) and PLAN-REVIEW.
- Do not use `planner` or `executor` unless the owner explicitly asks; external plans have no workflow Complexity score.
- Before implementing, restate in one chat line what will change (the plan's goal). An external plan does not exempt the work from the Fast/Medium exclusions or BOUNDARY: anything touching auth, secrets, permissions, data deletion or migration, server or deploy behavior, dependencies or agent hooks still stops for normal approval.
- Then run the normal pipeline unchanged: implement → local checks → change review (REVIEW per `code-review`/`docs-review`) → OWNER-TESTS → HANDOFF → commit approval → push → Finalize. Map the plan's test steps onto OWNER-TESTS marking (`before commit` / `after push` / unmarked → guided steps before the commit question); record deviations in the plan's change/test sections, each one line — the change review checks them as usual.
- If the external plan is wrong, risky or contradicts the repo's KIs → HALT/CANDOR as usual; the owner can send it back to the external tool for a new plan.
