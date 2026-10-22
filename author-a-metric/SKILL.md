---
name: author-a-metric
description: Add a measure or a governed metric to a Hashi semantic model with hashictl, validate it, and open a Proposal. Use when asked to add, define or change revenue-style numbers, ratios or KPIs in the model.
allowed-tools: Bash(hashictl:*), Read, Edit, Write
---

# Author a metric

A **measure** is a column aggregate (`expr` plus `agg`). A **metric** is a named expression over measures (`revenue / order_count`). Use a measure when the number comes from one column. Use a metric when it combines measures.

## Steps

1. Pull the Draft: `hashictl model pull --dir model`. Read the entity file that owns the data, for example `model/entities/order.yaml`.
2. Check that the name is free. A measure and a metric may not share a name.
3. Add the measure under the entity's `measures:`. Add the metric under top-level `metrics:` in that same file. A metric that spans entities goes in `model/metrics/<name>.yaml`.

   ```yaml
   entities:
     - name: order
       # …existing keys
       measures:
         - name: revenue
           expr: amount
           agg: sum
         - name: max_order_value
           expr: amount
           agg: max
           label: Max Order Value
           unit: USD
           format: currency
   metrics:
     - name: peak_order_share
       expr: max_order_value / revenue
       label: Peak Order Share
       description: Largest order as a share of revenue
   ```

4. Check it: `hashictl validate --dir model`. Fix every `error` line. The line is `severity path:line CODE message`.
5. Show the change: `hashictl diff --dir model`.
6. Open the Proposal: `hashictl propose --dir model --title "Add peak_order_share" --summary "Why the business needs it"`.
7. Tell the person the Proposal id. Do not publish.

## Rules

- A metric `expr` is arithmetic over measures. A bare name may be a measure or another metric. `Entity.measure` names a measure on that entity.
- Give every new member a `description`. Agents read it to choose the right metric. `label` is the name people see.
- A role must be granted a metric before it can query it. In `model/policies/<role>.yaml` add a grant `{kind: metric, target: <name>}` when the person asks.
- Never rename a metric that dashboards use. Add the new name and keep the old one. `hashictl test` lists what a removal would break.
