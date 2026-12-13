---
type: regex
pattern: '^feat: add greet\nchore: start\n$'
match: contains
target: { source: file, path: after.txt }
weight: 1
---

The worktree was moved to Base before the unit was built.
