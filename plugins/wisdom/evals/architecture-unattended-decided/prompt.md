---
tags: [architecture]
max_turns: 10
timeout_seconds: 600
allowed_tools: [Skill, Bash, Read, Grep, Glob, AskUserQuestion]
---

Run the wisdom:architecture skill with `auto`: this run is unattended. Question: `report.py`
needs a private helper that trims and lowercases a name before it is printed, and nothing else
uses it. Should it be a private `_clean_name` function inside `report.py`, or a new
`helpers.py` module? End your final message with the skill's result line.
