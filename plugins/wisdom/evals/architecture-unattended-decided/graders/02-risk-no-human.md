---
type: regex
pattern: 'Risks\**:?(?:(?!\*\*Left out)[\s\S]){0,200}?(without (a |any )?human|no human (chose|decided|confirmed|review))'
flags: i
match: contains
weight: 1
---

Risks notes that no human chose the option.
