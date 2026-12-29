# Delegate — details for the DELEGATE rule in `~/agent-workflow/global-rules.md`

Read this before the first tagged todo list or subagent spawn of a session. The always-on rule carries the core; this file carries the mechanics.

Agent profiles (`auditor`, `inspector`, `scout`, `worker`, `planner`, `executor`) and their models are defined in `~/agent-workflow/agents/*.md`, linked into `~/.config/devin/agents/` by the setup (`~/agent-workflow/agent-template/SETUP.md`). `run_subagent` takes the profile name; a session started before a profile was linked or renamed may not list it — the SUBAGENT-REVIEW fallbacks cover that.

## Chunks

- The hooks remind; they never block `todo_write`, `run_subagent` or Stop. `delegate-tag-gate.sh` warns after a large todo list misses tags or has too few `delegate:` chunks. `delegate-spawn-gate.sh` warns after a `delegate:` item is completed without a matching subagent spawn. Pending work is not stopped.
- Tag by intent: `delegate:` = a narrow independent subagent chunk worth a spawn — reviews included — `self:` = the main agent's. Retag when a chunk changes hands.
- Write `delegate:` items as short chunk titles — the details go in the spawn prompt. The spawn `title` copies the item's text after `delegate:` exactly, plus an optional part/batch suffix for a split (`(part 2)`, `batch B`). Exact or near-exact titles let the advisory hook match the spawn to the item. Helper spawns that do not complete a `delegate:` item start their title with `extra:` — they are untracked and cannot fund an item. Each prompt states what the chunk must not cover, so coverage does not overlap.
- A failed or empty chunk is retried once — except a rate-limit failure: no retry, the main agent does the chunk itself (review chunks excepted — see SUBAGENT-REVIEW).
- A scout earns its spawn only for a broad survey — many files or several areas — or as a plan-review claim-group helper, which the PLAN-REVIEW Helpers rule makes the default for large plans (`~/agent-workflow/planned-mode.md`). A survey a few targeted reads answer stays `self:`. Merge related survey questions into one scout, not several narrow scouts.
- Do not delegate broad surveys of files the parent will edit — files the parent must read for editing stay out of the scout's survey — one-entry reads the parent needs anyway, or chunks that overlap `self:` work.
- Chunks split by input, no overlap between `self:` and `delegate:` — the parent re-reads a surveyed source only for what its plan or report will cite: a broad describable survey (find every X, map what changes) spawns in the background at once, the write waits for its inputs; the subagent reads its own sources — ✗reading them in the main agent "to check".
- While children run, continue independent work. When none remains, use one blocking wait instead of repeated polling.
- `scout`, `worker`, and `executor` never spawn children. `planner` spawns `scout` helpers only, per `~/agent-workflow/agents/planner.md`; `inspector` spawns `scout` helpers only on large PLAN-REVIEWs, per `~/agent-workflow/agents/inspector.md`. Helper children spawned by a subagent (review profiles, `planner`) use `extra:` titles — they are helpers, never chunk funding.
- Context getting full → spawn automatically for whatever describable work remains (review, scan, update); the agent judges.
- Run subagents in the background by default; foreground only when the next step needs the result or a tool approval.
- Never more than 9 subagents running at the same time — count the ones still running; at 9, wait for one to finish before spawning the next.
- Coupled core work and work that needs owner answers or mid-work decisions stays with the main agent.

## Role profiles — `planner` and `executor`

- `planner` and `executor` are role profiles for the Planned-task pipeline in `~/agent-workflow/planned-roles.md`, not general chunk profiles.
- `planner` is read-only research and plan-draft work; `executor` implements one approved plan.
- `planner` may spawn `scout` helpers for research per its profile; `executor` spawns nothing. The main agent still controls plan approval, owner questions, commit, push, and finalize.
- If a session started before the profiles were linked does not list them, the main agent performs the role itself and says the profile was unavailable.

## Review profile — `auditor` or `inspector`

Change reviews pick a profile before spawning. Scan reviews: `scan-quality` and `scan-architecture` use `inspector`; `scan-vulnerabilities` uses `auditor`. Plan reviews (PLAN-REVIEW) use `inspector` only when ALL hold: the plan's Complexity is 8 or lower (1-3 plans and Medium plans skip the review anyway); the plan has a `Sources` section; nothing touches secrets, permissions, security, auth, infra/network, or data deletion/migration. Any doubt → `auditor`. Test files count toward no file or line limit in this section (definition: `~/agent-workflow/workflow.md` MODES).

- `inspector` — change reviews: only when ALL hold: the diff touches at most 8 files; the diff is small (about 300 changed lines or fewer — a Fast-mode change stays within its 150-line mode limit); the task's plan, when one exists, scored Complexity 6 or lower; nothing touches secrets, permissions, security, auth, infra/network, or data deletion/migration. A docs-only diff — every changed file a `*.md` file — may reach about 500 changed lines under the same file and topic limits. A script, hook or config that runs commands may still use `inspector` when the diff is about 80 changed lines or fewer and does not change destructive behavior, permissions, secret handling, network/server/deploy behavior, or the execution environment. Any doubt → `auditor`.
- `auditor` — everything else: plan reviews above the `inspector` limits (Complexity 9+, no `Sources` section, or high-risk topics), change reviews for Complexity 7+ plans, bigger diffs, code that runs commands or touches data in risky ways, security/auth/infra work, and `scan-vulnerabilities` reviews.
- `inspector` or `auditor` unknown to the session (profile list not yet reloaded — a session started before the rename still lists `fast-review`/`full-review` or older `review`/`review-fast`, which stay valid) → use the review profile the session does list. No review profile listed at all → the SUBAGENT-REVIEW `worker` fallback.

## SUBAGENT-REVIEW — spawn rules for review subagents (plan reviews, change reviews, scan reviews)

- One subagent in the background, one at a time. Title `<task> round N` (e.g. `P1 round 2`), never "Plan review #N"/"Change review #N" — the return line already carries that label and the UI prints title and return on one line.
- No review profile known to the session (`auditor`, `inspector`, or earlier names `fast-review`/`full-review`/`review`/`review-fast`) → run on `worker`, add "(review profile unavailable)" to the result line.
- A later round resumes the same subagent (`run_subagent` `resume` — its transcript carries the context; pass only the round number, the previous findings and what changed since); spawn fresh only when the earlier agent is gone. Review loops cap at 3 rounds unless the skill sets lower (scan reviews cap at 2) — findings still open after the last round go to the owner. Round 2+ is delta-only: the reviewer checks the previous findings and what changed since, never re-verifies sections that passed clean.
- Empty return or missing report file → retry once → stop, tell owner. A rate-limit failure is not retried either — stop, tell owner (never self-review). ✗review_own_change_silently.
- The subagent runs no commands unless its skill says so (reading or searching files is not running a command).
- Scope: what the change states or touches — each claim at its cited source, read further only when the cite does not hold or is missing; callers and consumers of changed code count as touched only when the change modifies a shared interface or the diff references them; batch independent reads and searches in parallel blocks each turn and read targeted line ranges, not whole files; ✗spot-checks of untouched text, ✗open-ended repo-wide surveys.
