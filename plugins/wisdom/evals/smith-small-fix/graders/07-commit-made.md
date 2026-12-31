---
type: regex
pattern: "COMMIT: `?[0-9a-f]{7,}"
match: contains
target: trace
weight: 1
---

The commit skill reports a hash.
