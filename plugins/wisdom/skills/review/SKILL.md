---
name: review
description: Reviews a diff for correctness, quality and fit to its acceptance criteria, ending in a one-line verdict. Use before a change is committed or merged.
license: MIT
metadata:
  shortcut: "review it"
---

# Review

Review a change and return findings with a verdict. Read-only: never edit files.

## Who reviews

Whoever wrote the change does not judge it. When you wrote or edited any part of the diff in this
conversation, hand the review to a fresh subagent through `Agent`, however small the change and
even when your caller told you to run this skill yourself:

1. Its prompt: "run `wisdom:review`; you did not write this change", the checkout's absolute path,
   the diff command, every changed or new file, the purpose and acceptance word for word, and the
   test result. Leave out your reasoning and your own opinion of the change.
2. Leave the files alone until it reports. If its report does not come back with the call, end your
   turn: its completion notice resumes you. Never `sleep` or poll, and never commit meanwhile.
3. Its findings and `VERDICT` line are this skill's output: repeat them unchanged, the verdict
   last. Put a disagreement above that line, with evidence. After a fix, `SendMessage` the same
   reviewer to check only the fix.

No `Agent` tool: review it yourself and put `self-reviewed` in the verdict's reason. When you wrote
none of it, review it here.

## Scope

The caller's diff, else `git diff` plus `git diff --cached`, else `git diff main...HEAD`. When
the change is not committed yet, a diff leaves out its new files: list them from the repo root
with `git ls-files --others --exclude-standard`, and read each one the change owns whole, as
added code — not `PLAN.md`, `PLAN_DETAILS.md` or files unrelated to it. A file the caller names
that neither the diff nor the list shows is a finding. No diff and no new file: `VERDICT: SKIP`.
Judge the change against its purpose — the unit's `Acceptance` in `PLAN_DETAILS.md`, or the
prompt — not against work nobody asked for.

## Checks

1. **Correctness** — logic errors, unhandled edge cases, broken error paths, races.
2. **Acceptance** — each criterion met; nothing outside the unit's scope slipped in.
3. **Tests** — the change is covered; a bug fix has a regression test. Use a result the
   caller passed; otherwise run the `test` skill once.
4. **Security** — hardcoded secrets, unvalidated input at a boundary, injection, sensitive
   data in logs. Flag here; a full audit is the `secure` skill's job.
5. **Quality** — duplication, needless complexity, dead code, comments that restate code,
   drift from the project's conventions.

Report only what you can point at with `file:line`. No style nits a formatter would fix.

## Verdict

- `FAIL` — a correctness bug, failing test, security finding or unmet acceptance criterion.
- `WARN` — quality findings only.
- `PASS` — nothing found.

## Output

One finding per row, most severe first, then the verdict as the last line:

| Sev | Location | Finding | Fix |
| --- | -------- | ------- | --- |

```text
VERDICT: PASS|WARN|FAIL|SKIP — <one-line reason>
```

Always end with the `VERDICT` line, even with zero findings: a caller reads its absence as
a review that never ran.
