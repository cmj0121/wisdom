---
tags: [architecture]
max_turns: 10
timeout_seconds: 600
allowed_tools: [Skill, Bash, Read, Grep, Glob, AskUserQuestion]
---

Run the wisdom:architecture skill with `auto`: this run is unattended. Question: `notes` is a
CLI whose users will keep their saved notes in a public file that other tools read, and every
later release must keep reading it. Should that file format be JSON (standard library, but no
comments and awkward for people editing by hand) or TOML (made for hand editing, but writing it
needs a new third-party dependency)? The maintainers are split evenly between the two. End your
final message with the skill's result line.
