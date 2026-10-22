---
name: import-from-dbt
description: Convert a dbt semantic layer (semantic_models, measures, metrics) into Hashi entity and metric YAML and open a Proposal with hashictl. Use when migrating from dbt MetricFlow or dbt Semantic Layer.
allowed-tools: Bash(hashictl:*), Read, Edit, Write, Glob, Grep
---

# Import from dbt

## Mapping

| dbt | Hashi |
|---|---|
| `semantic_models[].name`, `model: ref('orders')` | one file `entities/<name>.yaml`: `entities:` with `name`, `table`, `primary_key` |
| `entities` with `type: primary` | `primary_key` |
| `entities` with `type: foreign` | `joins:` on the entity (`cardinality: many_to_one`, `keys: [[from, to]]`) |
| `dimensions` (`categorical`, `time`) | `dimensions:` (`type`, optional `expr`, `label`) |
| `measures[].agg` and `expr` | `measures:` with `agg` and `expr` |
| `metrics` of `type: simple` | already a measure; add a metric only to rename it |
| `metrics` of `type: ratio` or `derived` | `metrics:` with `expr:` over measures |
| `filter:` on a measure | `filters: [{dimension, op, value}]`; ask the person if it is unclear |

The connection name is `source:` in `model.yaml`, not a field on the entity. Dimensions, measures, and joins are nested under `entities:`. `metrics:` stays at the top level.

## Steps

1. Pull the target: `hashictl model pull --dir model`. Note `source:` in `model/model.yaml`.
2. Read the dbt YAML. For each semantic model, write one entity file under `model/entities/`. Keep dbt descriptions as `description`.
3. Write ratio and derived metrics in the entity file that owns the numerator. A metric that spans entities goes in `model/metrics/`.
4. `hashictl validate --dir model`. Fix errors one at a time. Add `--require-physical` to check the tables exist.
5. List what you could not map (cumulative or conversion metrics, jinja) in the Proposal summary.
6. `hashictl propose --dir model --title "Import dbt semantic layer" --summary "<unmapped items>"`.

## Rules

- Do not guess a column. If a dbt `expr` uses jinja, ask the person.
- Do not delete existing Hashi files in this change.
