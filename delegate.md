# Delegate — details for the DELEGATE rule in `~/agent-workflow/global-rules.md`

Read this before the first tagged todo list or subagent spawn of a session. The always-on rule carries the core; this file carries the mechanics.

Agent profiles (`auditor`, `inspector`, `intern`, `scout`, `worker`) and their models are defined in `~/agent-workflow/agents/*.md`, linked into `~/.config/devin/agents/` by the setup (`~/agent-workflow/agent-template/SETUP.md`). `run_subagent` takes the profile name; a session started before a profile was linked or renamed may not list it — the SUBAGENT-REVIEW fallbacks cover that.

## Chunks

- The hooks remind; they never block `todo_write`, `run_subagent` or Stop. `delegate-tag-gate.sh` warns after a large todo list misses tags or has too few `delegate:` chunks. `delegate-spawn-gate.sh` warns after a `delegate:` item is completed without a matching subagent spawn. Pending work is not stopped.
- Tag by intent: `delegate:` = a narrow independent subagent chunk worth a spawn — reviews included — `self:` = the main agent's. Retag when a chunk changes hands.
- Write `delegate:` items as short chunk titles — the details go in the spawn prompt. The spawn `title` copies the item's text after `delegate:` exactly, plus an optional part/batch suffix for a split (`(part 2)`, `batch B`). Exact or near-exact titles let the advisory hook match the spawn to the item. Helper spawns that do not complete a `delegate:` item start their title with `extra:` — they are untracked and cannot fund an item. Each prompt states what the chunk must not cover, so coverage does not overlap.
- A failed or empty chunk is retried once — except a rate-limit failure: no retry, the main agent does the chunk itself (review chunks excepted — see SUBAGENT-REVIEW).
- A scout earns its spawn only for a broad survey — many files or several areas — or as a plan-review claim-group helper, which the PLAN-REVIEW Helpers rule makes the default for large plans (`~/agent-workflow/planned-mode.md`). A survey a few targeted reads answer stays `self:`. Merge related survey questions into one scout, not several narrow scouts.
- Do not delegate broad surveys of files the parent will edit — files the parent must read for editing stay out of the scout's survey — one-entry reads the parent needs anyway, or chunks that overlap `self:` work.
- Chunks split by input, no overlap between `self:` and `delegate:` — the parent re-reads a surveyed source only for what its plan or report will cite: a broad describable survey (find every X, map what changes) spawns in the background at once, the write waits for its inputs; the subagent reads its own sources — ✗reading them in the main agent "to check".
- While children run, continue independent work. When none remains, use one blocking wait instead of repeated polling.
- `scout` and `worker` never spawn children. `inspector` spawns `scout` helpers only on large PLAN-REVIEWs, per `~/agent-workflow/agents/inspector.md`; `intern` never spawns children. Helper children spawned by a subagent (review profiles) use `extra:` titles — they are helpers, never chunk funding.
- Context getting full → spawn automatically for whatever describable work remains (review, scan, update); the agent judges.
- Run subagents in the background by default; foreground only when the next step needs the result or a tool approval.
- Never more than 9 subagents running at the same time — count the ones still running; at 9, wait for one to finish before spawning the next.
- Coupled core work and work that needs owner answers or mid-work decisions stays with the main agent.

## Review profile — `intern`, `inspector` or `auditor`

Change reviews (REVIEW in `~/agent-workflow/workflow.md`) pick a tier by the diff's size and risk, judged at review time on the actual diff (test files count toward no file or line limit — `~/agent-workflow/workflow.md` MODES):
- no review — a trivial value tweak (one constant, parameter, string or config value changed, no logic change) or the REVIEW exemptions (work-log only, docs/comments only);
- `intern` — small: within Fast limits (≤8 files, ≤250 changed lines) and none of the Fast exclusions (auth, secrets, permissions, data deletion/migration, server/deploy behavior, dependencies, agent hooks);
- `inspector` — medium: ≤15 files and ≤400 changed lines (test files not counted), no exclusions;
- `auditor` — everything else: above the `inspector` limits (over 15 files or 400 changed lines), or any change touching the exclusions; any doubt → `auditor`.

Scan reviews: `scan-quality` and `scan-architecture` use `inspector`; `scan-vulnerabilities` uses `auditor`. Plan reviews (PLAN-REVIEW) use `inspector` only when ALL hold: the plan's Complexity is 8 or lower (1-3 plans and Medium plans skip the review anyway); the plan has a `Sources` section; nothing touches secrets, permissions, security, auth, infra/network, or data deletion/migration. Any doubt → `auditor`.

- `intern` — small low-risk change reviews only; never spawns children.
- `inspector` — medium change reviews, plan reviews and `scan-quality`/`scan-architecture` scans that meet the conditions above; any doubt → `auditor`.
- `auditor` — everything else: big or risky change reviews, plan reviews above the `inspector` limits, bigger or riskier reviews, security/auth/infra work, and `scan-vulnerabilities` reviews.
- `intern`, `inspector` or `auditor` unknown to the session (profile list not yet reloaded — a session started before a profile was linked or renamed may list older names such as `fast-review`/`full-review`/`review`/`review-fast`, which stay valid) → use the review profile the session does list. No review profile listed at all → the SUBAGENT-REVIEW `worker` fallback.

## SUBAGENT-REVIEW — spawn rules for review subagents (plan reviews, scan reviews, change reviews)

- One subagent in the background, one at a time. Title `<task> round N` (e.g. `P1 round 2`, `change round 1`), never "Plan review #N"/"Scan review #N"/"Change review #N" — the return line already carries that label and the UI prints title and return on one line.
- No review profile known to the session (`intern`, `inspector`, `auditor`, or earlier names `fast-review`/`full-review`/`review`/`review-fast`) → run on `worker`, add "(review profile unavailable)" to the result line.
- A later round resumes the same subagent (`run_subagent` `resume` — its transcript carries the context; pass only the round number, the previous findings and what changed since); spawn fresh only when the earlier agent is gone. Review loops cap at 3 rounds unless the skill sets lower (scan reviews cap at 2) — findings still open after the last round go to the owner. Round 2+ is delta-only: the reviewer checks the previous findings and what changed since, never re-verifies sections that passed clean.
- Empty return or missing report file → retry once → stop, tell owner. A rate-limit failure is not retried either — stop, tell owner (never self-review). ✗review_own_change_silently.
- The subagent runs no commands unless its skill says so (reading or searching files is not running a command).
- Scope: what the change states or touches — each claim at its cited source, read further only when the cite does not hold or is missing; callers and consumers of changed code count as touched only when the change modifies a shared interface or the diff references them; batch independent reads and searches in parallel blocks each turn and read targeted line ranges, not whole files; ✗spot-checks of untouched text, ✗open-ended repo-wide surveys.
