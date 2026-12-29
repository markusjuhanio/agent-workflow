# Medium mode — the lean plan path for low-risk code/config changes

Read this when `~/agent-workflow/workflow.md` MODES picks Medium: a change that does not fit Fast but fits the Medium limits there; the owner can also force it by writing "medium". This file is self-contained — a normal Medium task never opens `~/agent-workflow/planned-mode.md`. Planned tasks read that file instead.

## Rules

- Hard limits: at most 10 files (test files not counted — `~/agent-workflow/workflow.md` MODES), at most 400 changed lines, local and reversible; the Fast exclusions apply (no auth, secrets, permissions, data deletion or migration, server or deploy behavior, dependencies, agent hooks).
- Size first: past ~5 commands or ~25 files the count is a signal, not a trigger — a Medium plan never exceeds 10 files anyway; past that, propose a split to the owner before planning.
- Native plan file: when the `write_plan` tool is available, use it from the first draft and keep updating the same file; never keep a second copy (Devin-native plan under `~/.devin/plans/`). When `write_plan` is not available, write the same Markdown to `$SCRATCH/plans/<slug>.md`.
- Native approval: when `exit_plan_mode` is available, use it only after `check-plan.sh` passes and the self-review is done. Do not ask "Approve the plan?" in chat first. The owner can review, edit or comment in the native plan view; the approved file content returned by the tool is the source of truth. When `exit_plan_mode` is not available, use the PLAN-CHAT fallback (`~/agent-workflow/planned-mode.md` → PLAN-CHAT — the only section of that file a Medium task may open).
- Pre-approved: owner wrote "pre-approved" in the task prompt → `~/agent-workflow/workflow.md` PRE-APPROVED; the approval steps count as done, reviews and owner tests still run.
- Header: the plan carries `Repo: <absolute path of the repo root>`, `Mode: Medium` and `Complexity: N/10 — <plain-English reason>` near the top; paths in "Files to Modify" are absolute.
- Complexity: the score covers execution risk and review risk, not effort alone. Guide: 1-3 isolated, low-risk change; 4-7 several modules, callers or moderate risk; 8-10 architecture, migration, broad coupling or high ambiguity. A Medium plan scoring 6-10 becomes Planned before approval. After approval implementation continues in this session unless asked for a fresh session. Work that grows past the Medium limits mid-work → stop and tell the owner.
- Context first: gather per SEARCH (`~/agent-workflow/global-rules.md`) — locate the files the change touches, read only the sections needed; plan claims cite what was read (file:line).
- No `planner`/`executor` roles — `~/agent-workflow/planned-roles.md` is Planned-only; the main agent writes and implements the plan itself.
- No independent plan-review subagent — the agent runs the self-review checklist below.

## Medium plan format

The owner part comes first and ends at a `---` rule; keep it short and easy to scan. The agent part starts after the rule.

```markdown
## Description

- 1–3 short sentences in plain English: what the change does and why — no file names or internal terms.

## User Review Required

- Only questions, breaking changes, trade-offs or risks the owner must weigh.
- Omit this whole section when there are none; GitHub alert (`> **IMPORTANT**` etc.) for a critical item.

## Proposed Changes

- 2–5 short bullets: what changes, why, and the owner-visible risk or rollback — plain English, file lists stay in the agent part.

## Verification Plan

### Manual Verification

- Owner tests after implementation, in order; only tests the agent cannot run itself.
- Each step: what it checks + where (Mac or server), one command in a code block, expected result.
- Mark each step `before commit` or `after push`; a read-only step that does not depend on another step may also be marked `independent`.
- No placeholders. An expected exit code is checked by its own next step, `echo $?`.
- None → `Nothing to test: <reason>`.

---

## Agent Implementation Details

### Implementation Steps

1. Ordered implementation steps for the agent.

### Automated Tests

- Exact commands the agent will run.
- Say which tests are existing and which are new.

### Files to Modify

**area or component**

- [MODIFY] [file basename](file:///absolute/path) — what changes
- [NEW] [file basename](file:///absolute/path) — what it adds
- [DELETE] [file basename](file:///absolute/path) — why it is removed

### Risks and Limits

- Main implementation risks, what the change will not cover, and the rollback or escape path.
```

Format rules:

- The owner part must explain the change in plain English (`~/agent-workflow/workflow.md` OWNER-CHAT) before any technical detail: the problem now, what will change, the result, what stays the same, what the owner must do. "Description" is required and comes first — `check-plan.sh` enforces it.
- "Files to Modify" groups files by area with a bold label; each line has the exact shape `- [TAG] [basename](file:///absolute/path) — change`; encode spaces in the file URL as `%20`; a `[NEW]` line that intentionally creates a missing parent ends with `(create parent)`.
- A Medium plan has no `Sources`, `Docs to Update`, `Couplings`, `Success Criteria` or `Resume State` sections; docs that change are listed under "Files to Modify" and risk coverage lives in "Risks and Limits".
- A plan that adds a part to work around another names the simpler alternative and why not.

## Self-review checklist

The same checks a Planned plan review applies — run them yourself, no subagent. A finding = matters for the outcome: wrong/unsafe behavior, a command not doing what it says, unsupported claim, broken rule, text the owner would misunderstand, clearly simpler way. ✗taste/style/rewording — not findings.

- Every factual claim about repo/server/tools has a source (file:line, owner output, vendor doc) and matches it — no source = finding.
- Every Manual Verification command does what its check line says, runs as written (no placeholders, right flags, sudo where needed) and prints no secret.
- Safe step order — data saved before anything is moved/deleted, irreversible steps last with owner confirmation.
- "Proposed Changes" matches the agent part (risks, lost data, decisions).
- The owner part clearly answers: the problem now, what will change, the result, what stays the same, what the owner must do — in plain English with no internal names.
- The intended change does not duplicate data or logic that already exists elsewhere — check with targeted greps for the planned names; a second copy kept in sync still counts as duplication unless reuse is not possible.
- Structural "boring code" gate (`~/agent-workflow/global-rules.md` CODE-STYLE): linear top-to-bottom flow, upfront guard clauses, max 2 nesting levels, no single-use helper extraction without a clear standalone responsibility, no deep inheritance or wrapper layers, no hidden side effects or implicit state — reject any planned design that violates these.

## Pipeline

1. Write the plan per the format above.
2. Run `~/agent-workflow/scripts/check-plan.sh <plan file>` until it prints `plan ok`.
3. Self-review the plan against the checklist above. Findings → fix the plan → `check-plan.sh` again; cap 3 rounds — findings still open after round 3 go to the owner in the approval request.
4. Add one top metadata line: `Plan review: skipped — Medium mode`.
5. Approval: native `exit_plan_mode` when available; else show PLAN-CHAT (`~/agent-workflow/planned-mode.md` → PLAN-CHAT — read that section only).
6. On approval: `save-progress` (Plan approved, not started) → implement → local checks → review step (`~/agent-workflow/workflow.md` REVIEW) → update the plan's "Proposed Changes" and "Manual Verification" to what was built (each deviation one line) → OWNER-TESTS `before commit` → HANDOFF → on approval commit and push → OWNER-TESTS `after push` → the Finalize question (merged into the commit question when `~/agent-workflow/handoff.md` allows).
