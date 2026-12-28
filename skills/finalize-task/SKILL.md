---
name: finalize-task
description: >-
  Finalize a finished task after commit, push, deploy and outside checks. Use when
  the owner says "finalize", "viimeistele" or "task is done", and for the
  one-commit finish before an approved commit.
---

# Finalize Task

Paths: per `~/agent-workflow/workflow.md` ROOTS (`$PROJ`, `$SCRATCH`, KIs, work log, reports, owner docs).

Marks the newest work-log entry done after checking it really is. Stop at the first failed check, say what is missing and wait.

When a task implements a step, item or bullet of a decision report or the work order, mark that entry done there (date and commit subject) in the same commit; the work order is not a file → the owner marks it. These marks are a docs change: run the review step (REVIEW → `docs-review`, unless REVIEW exempts it as a tiny docs diff) right after step 5 Record, before the archive step.

1. **Git**: `git status -sb` → clean tree and not ahead of origin. Otherwise list uncommitted or unpushed changes; committing and pushing follow `$PROJ/docs/ki/conventions.md` → Git
2. **TODOs**: no `[ ]` left in the entry. For each open item ask the owner: done (needs evidence from this session), carry to a new entry, drop (owner's words recorded), or — for work deferred beyond this task — record it in the work order (not a file → the owner records it; the item then drops, his words recorded)
3. **Deploy**: if the commits touch paths that need a deploy (`$PROJ/docs/ki/conventions.md` → Deploy), ask the owner for the output of the confirm command listed there and require that it shows the pushed commit or version as deployed. Changes outside those paths, or Deploy `none`: "Not needed"
4. **Outside verification**: every change that can only be checked outside the workspace (server, production, external service) has owner-provided output under Evidence → Verified; otherwise ask for it (one step at a time)
5. **Record**: set Pushed, Deployed, Verification Status and `**Status**: Done` in the entry; Git Context lists the commits (short hash + subject from `git log --oneline`). Then delete the scratch files: `$SCRATCH/reports/verification-findings.md` and `$SCRATCH/reports/review.diff` (their results now live in the entry, and a stale copy would be misread as the next task's result), the plan file named under **Plan** if it is inside `$SCRATCH/plans/`, and every `*.prev.md` / `*.diff` left in `$SCRATCH/plans/` and `$SCRATCH/reports/` (scratch for the current task only — one task runs at a time, so older ones are leftovers and are deleted too) — a plan stays until the owner confirms its "Manual Verification" results; if they are still pending, ask for them before deleting (a plan with "Nothing to test" deletes as usual); a plan file kept by the tool outside the repo (`~/.devin/plans/`) is left alone
6. **Archive**: run `~/agent-workflow/scripts/archive-work-log.sh` (dry run), then `--apply` when it lists entries — no owner question, the move is reversible — and report what moved. The newest entry always stays in `$PROJ/docs/work-log.md`; a finished newest entry is archived on the next save, when a newer entry exists
7. **Commit**: the work-log close-out is routine — when the owner already said "commit and push", "finalize" or "task is done" for this task, that approval covers it: take the message from the `create-commit-msg` skill and commit + push per `$PROJ/docs/ki/conventions.md` → Git without a new question. Ask the owner only when no commit approval exists yet or the diff holds more than the work-log close-out and archive move.

Close: after the commit and push are confirmed, always print the final walkthrough — the plain-English summary of everything the task changed — then "Task finalized" on its own line.

## One-commit finish

When Deploy is "Not needed", no `[ ]` is left and no outside verification is pending, record the entry as finished before the task's own commit, so no second commit is needed: Pushed "With this commit", Deployed "Not needed", Status "Done", then scratch-file cleanup (step 5), archive (step 6) and the commit (step 7) as usual. After the push, confirm it in chat from `git status -sb`; the entry is not edited again.
