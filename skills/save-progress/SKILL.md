---
name: save-progress
description: >-
  Save work progress to the project work log ($PROJ/docs/work-log.md). Use when
  asked to save progress, before major context switches, at milestones, or after a
  plan is approved. Finished-task finalization uses finalize-task.
---

# Save Progress to Work Log

Paths: per `~/agent-workflow/workflow.md` ROOTS (`$PROJ`, `$SCRATCH`, KIs, work log, reports, owner docs).

## Procedure

1. **Gather Context**: objective, approach, key decisions, blockers, status and pending TODOs.

2. **Determine Entry Header**:
   - Format: `## [YYYY-MM-DD HH:MM] [repo] [branch] <brief title>`
   - Date and time from `date '+%F %H:%M'` (never guess)
   - Detect repo name with `basename "$(git rev-parse --show-toplevel)"`
   - Detect current git branch with `git rev-parse --abbrev-ref HEAD`
   - Create a concise, descriptive title for the work

3. **Structure the Entry**: this format (no previous entries → create the file with it). Keep it short: the log is read at the start of every task; details belong in commits, code and the plan. One line per bullet.

   ```markdown
   ## [YYYY-MM-DD HH:MM] [repo] [branch] <title>

   **Objective & Rationale**: <1–2 sentences: the problem or goal and why>

   **Implementation Plan Summary**:
   - <approach and key decisions, at most 4 bullets>

   **Walkthrough Summary**:
   - <what was done, problems hit and how they were solved, at most 5 bullets>

   **Evidence**:
   - Verified: <claim> — <how: file read, command + result, owner confirmation>
   - Unverified: <assumption or untested claim> — <how to check it>
   (Verified only with a file read, command output or owner confirmation from this session.)

   **Execution Rules**: <any constraints or rules to follow for future work>

   **Current Status / TODOs**:
   - [x] <completed items>
   - [ ] <pending items>

   **Blockers**: <one line, or "None">

   **Files Modified**: <list of files changed in this session, if any>
   **Plan**: <path of this task's plan file (native `~/.devin/plans/...` or fallback `$SCRATCH/plans/...`), or "None">
   **Git Context**: <relevant commit hashes, branch info, or "None if no commits">
   **Cycle**: Started <YYYY-MM-DD HH:MM>; Finished <YYYY-MM-DD HH:MM or "-">; Plan rounds <n or "-">; Change rounds <n or "-">; Owner steps <passed>/<total or "-">

   **Verification Status**: <"Reviewed - <profile>" (intern/inspector/auditor/worker) when the REVIEW subagent ran on this task's changed files; "No review - trivial change" when REVIEW skipped a trivial diff; "Not Verified" when files changed but REVIEW did not run; "N/A" when no files changed; an owner-requested independent review (code-review/docs-review) overrides with its findings result>
   **Pushed**: <"Yes (<short hash>)" if `git status -sb` shows nothing ahead of origin, "With this commit" for a one-commit finish (see `finalize-task`), "N/A" if the repo has no remote, otherwise "No">
   **Deployed**: <"Yes (<version or hash>)" only from owner-provided output of the confirm command (`$PROJ/docs/ki/conventions.md` → Deploy), "Not needed" for changes outside the paths that need a deploy or when Deploy is `none`, otherwise "No">
   **Status**: <"In progress" or "Done" (Done only via `finalize-task`)>
   ```

   Cycle guidance: keep the original Started time when updating an entry; set Finished only when Status becomes Done; count owner test steps only for this task.

4. **Check Verification Status**:
   - The REVIEW subagent ran on this task's changed files → "Reviewed - <profile>" (intern/inspector/auditor, or worker on the fallback); REVIEW skipped a trivial change → "No review - trivial change"; files changed but no review ran → "Not Verified"; no files changed → "N/A"
   - An owner-requested independent review still writes `$SCRATCH/reports/verification-findings.md` or the newest `$SCRATCH/reports/review-*.md`: open findings → "Verified - Issues Found"; none → "Verified - No Issues"
   - Determine "Pushed": run `git status -sb`; "Yes (<hash>)" only when the branch is not ahead of origin and the tree is clean
   - Determine "Deployed": never assume; use only output the owner pasted this session from the confirm command in `$PROJ/docs/ki/conventions.md` → Deploy, and only when it shows the pushed commit or version is the deployed one

5. **Write to Work Log**:
   - Read the current `$PROJ/docs/work-log.md` to understand the latest entry
   - Same task as the newest entry (same objective, work continues): update that entry in place (new time in the header, merged Walkthrough, Evidence and TODOs) instead of adding a second entry for it. New task: add the new entry at the top of the file (newest first)
   - Never copy an open `[ ]` item into two entries
   - Keep current state only (`~/agent-workflow/workflow.md` LOG): finished entries are archived, not deleted (step 6)
   - Preserve the exact formatting (spacing, bolding, list style)
   - Ensure markdown syntax is valid
   - No secrets or private data (`$PROJ/docs/ki/conventions.md` → Secrets): never write real tokens, passwords, keys or emails; describe them ("rotated the API token of service X")

6. **Archive Finished Entries** (keeps `$PROJ/docs/work-log.md` short, ~150 lines):
   - Run `~/agent-workflow/scripts/archive-work-log.sh` (dry run). It lists entries with no open `- [ ]` item, except the newest entry
   - If the dry run lists entries, run it with `--apply` without asking — the move is reversible, nothing is lost — and report the moved entries in the confirmation
   - An open TODO in an old entry is never dropped silently: carry it into the newest entry, or mark it `[x]` with evidence or as dropped by the owner, then re-run
   - The script moves entries unchanged to `$PROJ/docs/work-log-archive/YYYY-MM.md` (newest first); do not copy entries by hand

7. **Output Confirmation**:
   - Confirm the entry was added
   - Walkthrough: always print a plain-English summary of the task's changes for the owner (`~/agent-workflow/workflow.md` OWNER-CHAT) — what was done and why, problems hit and how they were solved; scale to the entry: a small save gets a few lines, a finished task gets the full picture
   - If the task is finished, use `finalize-task`; this procedure does not mark Status Done
   - Otherwise briefly say what is missing (open TODOs, not pushed, not deployed, unverified), and end the message with a ready prompt for a later session, in its own code block: `/resume-task <work-log entry title> — next: <the next step>` (e.g. `next: owner test step 2 on mini`)
   - Do not output the full entry (user can read the file)

## Plan approved, not started

The owner approves a plan (`planned-mode.md` / `medium-mode.md`) → write one work-log line before implementation starts — the task, the plan link, "approved, not started" — whether implementation continues in this session or a later one. No other cases.
