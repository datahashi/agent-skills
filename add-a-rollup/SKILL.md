---
name: add-a-rollup
description: Add a rollup (a pre-aggregated, cached table) to a Hashi model.yaml with hashictl so a slow, frequent query is answered without the warehouse. Use when a dashboard query is slow or costly.
allowed-tools: Bash(hashictl:*), Read, Edit, Write
---

# Add a rollup

A rollup stores one entity's measures grouped by chosen dimensions. A query it can answer skips the warehouse.

## Steps

1. Get the slow query's measures, dimensions, filters and time grain. Ask the person for them.
2. `hashictl model pull --dir model`. Open or create `model/model.yaml`.
3. Add the rollup. Include every dimension the query groups or filters by. Fewer dimensions is fine only for `sum`, `count`, `min` and `max`.

   ```yaml
   entities:
     - name: order
       # …existing keys
       dimensions:
         - name: status
           type: string
       measures:
         - name: revenue
           expr: amount
           agg: sum
         - name: order_count
           expr: id
           agg: count
   rollups:
     - name: revenue_by_status
       entity: order
       dimensions: [status]
       measures: [revenue, order_count]
       refresh:
         every: 1h
   ```

   For a time dimension use `{name: order_date, grain: day}`. A coarser query grain is still served.
4. `hashictl validate --dir model`, then `hashictl diff --dir model`.
5. `hashictl propose --dir model --title "Add revenue_by_status rollup"`.

## Rules

- A rollup is built on publish and refreshed on its schedule. It does not change the model version.
- Do not add a rollup for a query that runs rarely.
- A rolling-window or snapshot measure cannot be stored in a rollup.
