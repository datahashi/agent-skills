---
name: fix-a-failing-test
description: Diagnose and fix a Hashi model that fails validation or a model test, using hashictl validate, diff and test. Use when validate prints errors, a publish was refused, or a model test reports a row diff.
allowed-tools: Bash(hashictl:*), Read, Edit
---

# Fix a failing test

## Steps

1. Pull a fresh copy: `hashictl model pull --dir model` (or reuse the folder you edited).
2. Run `hashictl validate --dir model`. Each line is `severity path:line CODE message`. Fix the first `error` only, then run it again: one error often causes the next ones.
3. If validate is clean but a publish was refused, run `hashictl test`. It lists measures and metrics a publish would remove or rename that stored dashboards still use. Keep the old name until the dashboards move.
4. If a model test in `model.yaml` (`tests:`) fails, read its `expect`. Decide which side is wrong:
   - The model changed on purpose: update `expect.rows`. Say why in the Proposal summary.
   - The model broke by accident: fix the model, not the test.
5. `hashictl diff --dir model` to confirm the change is the smallest that works, then `hashictl propose`.

## Rules

- Never delete or loosen a test to make it pass. Never widen `tolerance` without a reason in the summary.
- Do not publish. A person approves the Proposal.
