---
name: debug-a-query
description: Find why a Hashi governed query returns wrong rows, no rows, or is refused, using hashictl query, validate and diff. Use when a number looks wrong or a role cannot see a metric.
allowed-tools: Bash(hashictl:*), Read, Edit
---

# Debug a query

## Steps

1. Reproduce it as the same member and role:

   ```
   hashictl query --role analyst --json '{"measures":[{"name":"revenue","entity":"order"}]}'
   ```

2. Read the error first. It names the cause:
   - unknown member: the name or entity is wrong. Run `hashictl model pull --dir model` and search the files.
   - forbidden or not granted: the role has no grant. Read `model/policies/<role>.yaml` (`kind` and `target`).
   - empty rows with a row filter: the role's `current_user.<claim>` value does not match the data.
3. Cut the query down. Run one measure with no dimension, then add one dimension at a time until the rows change.
4. Compare the measure with its source: read `expr`, `agg` and `table` in `model/entities/<name>.yaml`. Check `filters` on the measure.
5. If the model is wrong, edit the file, run `hashictl validate --dir model`, then `hashictl propose`.

## Rules

- `hashictl query` runs as the signed-in member under that member's policy. Do not try to get around a refusal; a refusal is the policy working.
- Report what you found even when you change nothing.
