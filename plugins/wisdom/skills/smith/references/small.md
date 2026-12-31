# Small work

One unit, from idea to merged PR, with one checkpoint: the merge. There are no plan files, no
`wisdom:challenge` and no `wisdom:history`; remote CI runs the full suite. Smith's ground rules hold,
except that Smith runs `wisdom:code` and `wisdom:commit` inline, and that
each small fix gets its own branch and PR. Only the review needs a fresh subagent.

Giving small work to `smith` is the user's request to push this one branch and open its PR, under `afk`
too: do not ask first. Never force-push.

**No longer small?** The moment a condition in Smith's step 0 stops holding, stop, keep the branch,
say which one in one line, and go to Smith's step 1 with the work so far as input. An open PR stays
open; tell the user. Work never moves the other way, from the full flow to this one. Fix
commits made after the PR opens do not break "one commit".

## Steps

1. **Say it** in one line, without waiting: the goal, one testable acceptance sentence, "small".
2. **Branch.** `gh repo view --json nameWithOwner,defaultBranchRef` names the GitHub repo and its
   default branch, `<base>`; `<remote>` is the one in `git remote -v` that points there. None, or `gh`
   fails: see **Without CI**. Uncommitted changes the work did not make: stop and tell the user.

   ```bash
   git fetch <remote> <base>
   git checkout --no-track -b fix/<slug> <remote>/<base>   # feat/<slug> for a feature
   ```

   It starts from the remote's base so that unpushed local commits never reach the PR. When the work
   depends on such a commit, stop and tell the user.

3. **Build.** Run `wisdom:code` with the goal, the acceptance and "take no baseline; the full suite
   runs in CI". A user-visible change then gets `wisdom:docs`, so one commit and one review cover both.
   `CODE: BLOCKED` or `DOCS: BLOCKED` → stop and tell the user why.
4. **Review.** A new subagent runs `wisdom:review` on the uncommitted diff, given the acceptance, the
   changed files and the `Tests` line, and ends in the skill's `VERDICT:` line. Keep its agent ID.
   - `VERDICT: PASS` → commit.
   - `VERDICT: WARN` → fix what is cheap and re-review; else accept it and note it for the checkpoint.
   - `VERDICT: FAIL` → fix through `wisdom:code`, then `SendMessage` the same reviewer to check the fix.
   - `VERDICT: SKIP` → there is no diff: stop and tell the user.
5. **Commit.** `git add` the changed files by name, then `wisdom:commit`. On `COMMIT: FAILED`, fix the
   reason, re-review if code changed, and commit again.
6. **Push and open the PR.** The body says what changed and why, the acceptance and the verdict, with
   `Closes #<n>` only when the work came from that issue and finishes it.

   ```bash
   git push -u <remote> <branch> && git rev-parse HEAD   # note the SHA: it is what CI tests
   gh pr create --base <base> --head <branch> --title "<commit subject>" --body-file <file>
   ```

7. **Wait for CI** with one Bash call in the background, and act when it reports back. Never poll it.

   ```bash
   sleep 20; gh pr checks <n> --watch   # the sleep lets the checks register
   ```

   - Exit 0 → checkpoint.
   - `no checks reported` → when a workflow in the repo runs on pull requests, make the same call once
     more. Still none: the PR has no CI; run the full suite locally, as in Smith's step 3 Test,
     and push any fix it needs.
   - A check failed → read `gh run view <run-id> --log-failed | tail -n 50`. Caused by this change: fix
     it, review and commit as above, push, and wait again; the second failed round stops. Not caused by
     it (the base is red, the runner broke): stop and tell the user.

8. **Checkpoint: merge.** Show the PR link, the commit, the verdict, the CI result and any accepted
   `WARN`. Ask for approval. A change asked for here goes through steps 3–5, a push and step 7 again
   before the checkpoint is re-shown. On approval, merge the last pushed SHA that passed, written out:

   ```bash
   gh pr merge <n> --merge --delete-branch --match-head-commit <sha>
   ```

   Refused (a required review, a moved head): report it, never `--admin`. Then, on `<base>`,
   `git pull --ff-only <remote> <base>`; if it cannot fast-forward, leave it and tell the user.

End with Smith's **Report**.

## Without CI

With no GitHub remote or no working `gh`, or when the fetch, the push or `gh pr create` fails, do
not try another remote. Say so in one line, with the remote branch if one was already pushed, and
build on a branch from the local default branch, or keep the branch already made. Run the full suite
locally as in Smith's step 3 Test. At the checkpoint, show its result in place of CI's; on approval
merge as in Smith's step 6, which has no plan files to remove here.
