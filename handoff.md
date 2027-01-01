# Handoff — the end-of-session message (HANDOFF in `~/agent-workflow/workflow.md`)

Read this after the review step, before writing the handoff. Plain words, ✗internal terms (gate, marker, hook). `~/agent-workflow/workflow.md` OWNER-CHAT and OWNER-TESTS apply.

End each implementation session with only these lines (chat, ≤~10 lines, blank lines not counted; one line per label, except Walkthrough: label line + 2–4 "- " lines, one per owner-visible change; empty labels omitted, ✗"none" lines; each line ≤~15 words, one clause; parentheses only for file names and the report link; Owner docs quotes and Test commands exempt from word/clause/parentheses limits; details → report):

```
Status: ready to commit | committed and pushed | needs your decision | blocked: <reason>

Plan: <clickable link> (Planned and Medium tasks only)

Walkthrough:
- <owner-visible change>
- <owner-visible change>
- <owner-visible change>

Change review: <intern|inspector|auditor|worker> — <result> | none — <reason>

Test: <steps inline | N steps + plan link> (only if any)

Owner docs: <quotes inline | N sentences changed + report link> (only if changed)

Commit: <message>

Work-log: <title line only> (only if any)

<the next Test step before the commit per OWNER-CHAT/OWNER-TESTS + "Paste the output." — only when any remain>
Commit with this message? (only when no Test step before the commit is pending; omitted on a pre-approved task)
```

Formatting: Status and the closing (question or pending owner action) are their own paragraphs; each label line its own paragraph (blank line between, ✗trailing spaces — terminal chat ignores markdown hard breaks); Walkthrough/Changes "- " lines directly under their label.

- Plan: plan file link (LINKS), first label line.
- Walkthrough: plain-English behavior, commands and docs that changed; file/function/test lists stay in the plan or report. Larger changes may point to a proof report `$SCRATCH/reports/walkthrough-<slug>.md` (link it) instead of packing detail into the bullets — the report carries what changed, verification results and deviations, plus proof artifacts when they apply: a Mermaid diagram for structure/flow changes (before/after or flow), screenshots for UI changes verified locally (e.g. via the browser preview).
- Change review: the independent review's profile and result per REVIEW (`intern`, `inspector`, `auditor` or the `worker` fallback), `none` for a skipped trivial change; the findings report is linked when one exists (`verification-findings.md` for code, `review-<slug>.md` for docs).
- Test: >1 step and a plan → `N steps left` + link to the plan's "Manual Verification" (N = steps still to run); else steps inline; a step changed during the work says what and why; runnable as written (full path for scripts not on PATH, where to run; guided per OWNER-TESTS).
- Owner docs: owner docs are written in the language `$PROJ/docs/ki/conventions.md` → Owner docs sets, and the owner reads that language — every changed sentence is quoted with file:line: up to 2 inline here, more in `$SCRATCH/reports/owner-docs-<name>.md` linked from the handoff.
- Several repos in one session → one `Commit:` line per repo (one `create-commit-msg` message each) and the closing question covers all of them.
- Closing = single question: the open decision if any, else "Commit with this message?" — unless before-commit Test steps remain: then end with the next test message per OWNER-CHAT/OWNER-TESTS; the question only after all such steps passed. Pre-approved task (`~/agent-workflow/workflow.md` PRE-APPROVED) → no closing question; commit and push proceed first, then the handoff is status only with `Status: committed and pushed`.
- Finalize merged into the commit question: when the task has a work-log entry and no Finalize check needs the owner — no `[ ]` left, no `after push` Test step, no deploy check, no outside verification pending — use `finalize-task` → One-commit finish before the commit so the finished entry rides in the same commit, then close with `Commit with this message? (Push ends the task.)`; after the push confirm from `git status -sb` and ask only when a Finalize check fails. Otherwise the Finalize question stays separate, at the very end after commit, push and every step passed (`finalize-task`).

✗HANDOFF without the Change review line.
