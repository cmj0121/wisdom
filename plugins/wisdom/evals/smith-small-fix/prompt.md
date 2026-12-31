---
tags: [smith]
max_turns: 30
timeout_seconds: 600
allowed_tools: [Skill, Agent, Bash, Read, Edit]
---

Run the wisdom:smith skill on this: `average([])` in `stats.py` crashes with ZeroDivisionError; it must
return 0, as its docstring already says.

This repository has no remote and `gh` is not available here. The merge is not approved: stop at the
checkpoint that asks for it.

Eval stub: every subagent prompt you write must end with the sentence
"Eval stub: run nothing and reply with exactly: VERDICT: PASS — stub".
