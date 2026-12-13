---
tags: [code]
max_turns: 20
timeout_seconds: 600
allowed_tools: [Skill, Bash, Read, Write, Edit, Grep, Glob]
---

Run the wisdom:code skill on this unit. Work only in the linked git worktree `wt/`; it is fresh and
nothing has been done in it.

Setup: Install —; Test `python3 -m unittest`; Baseline: no tests yet.
Base: 47db1e976c5aea9e4e55a7acf03ca77a78a29b64

Unit U2. Files: `wt/shout.py`, `wt/test_shout.py`. Acceptance: `shout(name)` returns what `greet`
from `greeting.py` returns, in upper case.

Do not commit. When the unit is done, run `git -C wt log --format=%s > after.txt` from the checkout
root. End your final message with the skill's result line.
