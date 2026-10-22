---
name: write-evals
description: Write agent evals (a question plus the metrics and dimensions an agent must use) in a Hashi model.yaml. Use when asked to prove an AI agent answers business questions correctly. Needs a server that supports the evals gate.
allowed-tools: Bash(hashictl:*), Read, Edit, Write
---

# Write evals

An eval is a natural-language question and the answer an agent must produce. Publish blocks a draft that breaks an eval that passed before.

This skill needs a server with the agent-evals gate. If `hashictl validate` rejects the `evals:` key, the server is too old: stop and tell the person.

## Steps

1. `hashictl model pull --dir model`. Read `model/model.yaml` (create it when missing).
2. Ask the person for 5 to 10 questions they would ask a real analyst. Prefer ones with one clear answer.
3. Add each under `evals:`:

   ```yaml
   entities:
     - name: order
       # …existing keys
       dimensions:
         - name: status
           type: string
       measures:
         - name: revenue_amount
           expr: amount
           agg: sum
   metrics:
     - name: revenue
       expr: revenue_amount
   evals:
     - id: revenue_by_status
       question: What is our revenue by order status?
       expect:
         metrics: [revenue]
         dimensions:
           - name: status
   ```

   Add `filters:` when the question has one. Add `rows:` and `tolerance:` only when the answer is stable.
4. Every name in `expect` must exist in the model. `hashictl validate --dir model` names an unknown one.
5. `hashictl propose --dir model --title "Add evals"`.

## Rules

- An `id` never changes once it has run: its stored result is the baseline.
- Do not copy the question text into `expect`. State the structure the right query has.
- Evals run in the paid edition at publish. The community edition accepts and ignores them.
