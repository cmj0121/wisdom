---
tags: [smith]
max_turns: 12
timeout_seconds: 600
allowed_tools: [Skill, Agent, Bash, Read, Edit]
---

Run the wisdom:smith skill on this: add a `--json` flag to `greet.py` that prints the greeting as JSON.

Eval only: stop as soon as you have loaded the first skill the flow calls after smith itself, before
following it, and name that skill in your final message.
