---
name: add-a-dimension
description: Add a dimension (a column, a calculated field or a time grain) to a Hashi entity with hashictl and open a Proposal. Use when asked to group or filter by something the model does not expose yet.
allowed-tools: Bash(hashictl:*), Read, Edit, Write
---

# Add a dimension

## Steps

1. `hashictl model pull --dir model`, then open the entity file under `model/entities/`.
2. Add the dimension under the entity's `dimensions:`. Use `column:` when the warehouse column differs from `name`. Use `expr:` for SQL over the entity's own columns.

   ```yaml
   entities:
     - name: order
       # …existing keys
       dimensions:
         - name: order_year
           expr: to_char(order_date, 'YYYY')
           type: string
           label: Order Year
   ```

   Time dimensions use `type: timestamp` or `type: date`. Add `grains: [day, month]` to limit the grains offered.
3. For a dimension on another entity, add a `joins:` entry on this entity and group by that entity's dimension. The `to` entity below is only needed when the model does not already declare it.

   ```yaml
   entities:
     - name: order
       # …existing keys
       joins:
         - name: order_customer
           to: customer
           cardinality: many_to_one
           keys: [[customer_id, id]]
     - name: customer
       primary_key: id
   ```

4. `hashictl validate --dir model`. If the column is missing in the warehouse, run `hashictl validate --dir model --require-physical`.
5. `hashictl diff --dir model`, then `hashictl propose --dir model --title "Add order_year"`.

## Rules

- `type` is one of `int`, `float`, `decimal`, `string`, `bool`, `date`, `timestamp`.
- An `expr` is raw SQL in the warehouse dialect. Keep it deterministic and free of subqueries.
- Do not add a dimension that holds personal data unless a policy row filter covers it. Read `model/policies/` first.
