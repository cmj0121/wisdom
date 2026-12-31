---
name: smith
description: Drives a piece of work from idea to merge, calling plan, then architecture, build, review and commit. Use for substantial work; plan alone stops at the plan.
license: MIT
metadata:
  shortcut: "smith"
---

# Smith

Coordinate; do not do the work. Every step below belongs to another skill, bar the suite run: call
it with the right input, read its result, decide what happens next.

## Ground rules

- **Two checkpoints.** Stop for the user to approve the plan (not for small work), and the merge. Also
  stop when a skill asks what only the user can answer, or a choice is hard to undo.
- **The plan files are the memory.** `PLAN.md` is Smith's view; `PLAN_DETAILS.md` holds what a
  subagent needs. Neither is committed, so a worktree lacks both: paste Setup, the unit's section
  and its decisions into the prompt, with the main checkout's absolute path to both as a fallback.
  Subagents only read them; Smith writes them, itself or through an inline
  `wisdom:architecture`, and updates `PLAN.md` before each step: a hook re-injects it after compaction.
- **Delegate every unit step.** Each skill run on a unit — code, review, fix, commit — goes to a
  subagent through `Agent`. Ask each to return only its fixed result line, plus one line per finding
  or failure on `WARN` or `FAIL`, no prose summary; a code subagent adds its Report block and any
  worktree path and branch. Smith reads those lines, never a diff, and drops a merged unit's reports.
- **No missing input is filled in.** A finished skill Smith routes on that returns no fixed result line
  is a gap: retry it once, then stop and tell the user; a review still without one leaves its unit
  unreviewed. Never write its result yourself. An agent waiting on its own background work is not done.
- **Two failed rounds** on the same unit or the same suite: stop and bring it to the user.
- **Language.** Checkpoints, the report, every progress line between steps and every question to
  the user are in `respond_in` (the `lingua` preference in context, else the user's language), held
  for the whole run, not only after a user prompt. Prompts to skills and subagents stay English.
- **One branch, one concept.** A branch delivers what one sentence names, at the highest level
  that fits, and stays simple and linear. Within a larger effort, an item of one or two commits
  joins its concept's branch, never its own; loose fixes share one `fix/<slug>` branch, a commit
  each, at most five, none needing a design of its own.
- **Never tag, release or push** unless the user asks in this conversation; a release is `wisdom:release`.
  One exception: small work pushes its own branch and opens a PR.

## 0. Size

Work is **small** only when all of these hold: one unit in one commit, part of no open branch's concept;
one reasonable reading; no change to a public interface, data format, dependency or how a service runs or
deploys; nothing in auth, secrets, crypto or untrusted input; `git revert` undoes it. Its size does not matter.
Small → [references/small.md](references/small.md) replaces steps 1–6. In doubt, or asked for the full flow → step 1.

## 1. Plan

Run `wisdom:plan` on the idea. Then have a subagent run `wisdom:challenge` on the plan:

- `VERDICT: GO` → note its top items as risks in `PLAN.md`.
- `VERDICT: PAUSE` → revise the named items, then `SendMessage` that challenger to re-check once.
- `VERDICT: RECONSIDER` → bring the finding to the user first.

**Checkpoint 1:** show the branch's concept in one sentence, the units and the open risks, plus
`Tests deferred`, recorded as a decision, when the plan is large enough for tests to wait; past
five units, propose a split. Wait for approval.

## 2. Architecture

Run every `architecture` unit here, never in Build, and mark it `done` in `PLAN.md`. Run
`wisdom:architecture` also when the plan adds a public interface (API, route, CLI flag, schema, file
format) or a dependency, and `wisdom:spec` when the builder would otherwise have to guess. A unit
that changes a visual interface gets `frontend-design:frontend-design` if installed — say so when
not. Never pass `wisdom:architecture` `auto`; `ARCHITECTURE: NEEDS_DECISION` → bring the question
to the user. With no `architecture` unit and an unchanged interface, skip this step.

## 3. Build

Create the branch first: `git checkout -b feat/<three-word-slug>`. Order the units into batches by
`Depends on`: a batch holds every unit whose dependencies are merged or `done`. For each batch:

1. **Code.** One subagent per unit, with `isolation: "worktree"` when the batch has several units.
   Its prompt: Setup, the unit's section, the plan paths, `Base: <the feature branch's full SHA now>`,
   "run `wisdom:code`", and "the full suite runs after merge". Keep its agent ID, worktree path and
   branch: the same subagent fixes and commits the unit. Tightly coupled units run one at a time, no
   worktree. With `Tests deferred`, each prompt adds "tests deferred", and one final unit writes all
   the tests.
   - `CODE: BLOCKED`, or a worktree whose `git rev-parse HEAD` is not `Base` → stop, tell the user why.
2. **Review.** One subagent per unit, the batch in parallel, each running `wisdom:review` on its
   unit's diff (in its worktree, if any) with the unit's `Acceptance`, the code report's `Files` (a
   diff omits new ones) and its `Tests` line, so no test is re-run; `Tests deferred`: the final unit's.
   Keep each reviewer's agent ID: a re-review goes to it by `SendMessage`, to check only the fix;
   one that cannot be resumed is replaced, with the whole diff.
3. **Route the verdict**, and write it to the unit's `Verdict` in `PLAN.md`:

   | Verdict         | Next                                                                   |
   | --------------- | ---------------------------------------------------------------------- |
   | `VERDICT: PASS` | commit                                                                 |
   | `VERDICT: WARN` | fix if the finding lines show it is cheap; else accept, note `WARN`    |
   | `VERDICT: FAIL` | `SendMessage` the findings to the unit's code subagent, then re-review |
   | `VERDICT: SKIP` | the unit left no diff: stop and tell the user; it is not `done`        |

   Design at fault: run `wisdom:architecture` inline, `SendMessage` the new Interface to the coder.

4. **Commit.** `SendMessage` the code subagent to `git add` the `Files` its report names, then run
   `wisdom:commit` in its worktree; a new subagent does so there, told those files, if it cannot be
   resumed. Only `COMMIT: <hash>` marks the unit `done`.
   - `COMMIT: FAILED` → `SendMessage` it the reason: fix, re-review if code changed, recommit.
5. **Merge** each committed worktree branch into the feature branch, one at a time. A conflict goes
   to a `wisdom:code` subagent, told the conflicted paths to fix and `git add`; review and commit again.
6. **Test.** Once the batch is merged, Smith itself runs Setup's `Test` through Bash on the feature
   branch, with a timeout the suite fits, reading only
   `log=$(mktemp); ( set -e; <Test> ) >"$log" 2>&1; rc=$?; tail -n 20 "$log"; echo "exit $rc"; (exit $rc)`. A one-unit
   batch built on the feature branch, whose `Tests` line is already a full-suite run, takes that
   instead.
   - Exit 0 → set `PLAN_DETAILS.md` Baseline to `PASS at <short SHA>` before the next batch; if one
     remains, print one line without stopping:
     `` At your next prompt: `/compact keep PLAN.md state and <goal>; drop unit reports and diffs` ``.
   - Moved to the background → never poll; at its completion notice, read `exit N` in the output file
     it names. Ended with no `exit N` line → it could not run: stop, tell the user.
   - Non-zero → a subagent runs `wisdom:test` to name the failures.
   - `RESULT: FAIL` → a new code subagent on the feature branch gets the failures and the `Files` of
     the units they touch; review, `git add` its report's `Files` and commit, run the suite again.
   - `RESULT: ERROR`, could not run, or `RESULT: PASS`, the runs disagree → stop, tell the user why.

## 4. Check

Run only the checks the change calls for, each in its own subagent, in parallel: `wisdom:docs` when it is
user-visible; `wisdom:secure` on the branch diff when it touches auth, input handling, secrets or crypto;
`wisdom:audit` when a manifest or lockfile changed; `wisdom:ops` when it changes how a service runs or
deploys. Then route each result:

- `DOCS: BLOCKED`, `SECURITY: FINDINGS`, `AUDIT: FINDINGS`, `OPS: BLOCK` → a new code subagent on the
  feature branch, then review and commit as in step 3; after `DOCS: BLOCKED`, re-run `wisdom:docs`.
- `DOCS: DONE` or `DOCS: SKIP`, no file changed → continue.
- `DOCS: DONE`, files changed → `SendMessage` that docs subagent to `git add` the files its report
  names and run `wisdom:commit`; if it cannot be resumed, a new subagent commits them.
  `COMMIT: FAILED` with changes → a new code subagent, then commit again.
- `AUDIT: INCOMPLETE`, `OPS: CONCERN` → report at the checkpoint, never silently accept.

## 5. Shape

A subagent runs `wisdom:history` on the feature branch, base `main`: it classifies as that skill's
body says and passes its script the manifest. Take its `HISTORY:` line.

- `HISTORY: SHAPED` or `HISTORY: UNCHANGED` → reviews still hold; do not re-run them.
- `HISTORY: ABORTED` → the branch did not move; show the reason at Checkpoint 2.

Then run the suite as in step 3's Test: step 4's commits are untested; a fix returns here.

## 6. Merge

**Checkpoint 2:** show `git log --oneline main..HEAD`, the `HISTORY:` result, the verdict of every
unit (from `PLAN.md`) and check, and anything accepted with a warning. A commit made after this goes
through `wisdom:review` and step 5 before it is re-shown. Ask for approval, then add one line:
`` `/compact keep PLAN.md state, the HISTORY result, checks and accepted WARNs; drop unit reports and diffs` ``.
On approval (a conflict goes as in step 3's Merge):

```bash
git checkout main
git merge --no-ff <branch>   # message: what the branch delivers; Closes: <issue> if any
git branch -d <branch>; rm PLAN.md PLAN_DETAILS.md
```

**Report** in at most five lines: what merged, what was deferred, and one thing to do differently.
