# Hashi agent skills

Skills that teach a coding agent (Claude Code, Cursor) to author a Hashi semantic model with `hashictl`. The agent edits YAML in a folder and opens a Proposal. A person approves it. Nothing here publishes without `--yes`.

| Skill | Use it to |
|---|---|
| `author-a-metric` | add a measure or a governed metric |
| `add-a-dimension` | add a column, a calculated field or a time grain |
| `fix-a-failing-test` | find why a model test or a validate run fails |
| `write-evals` | add agent evals to `model.yaml` (needs a server with the evals gate) |
| `import-from-dbt` | turn a dbt semantic layer into Hashi YAML |
| `debug-a-query` | find why a query returns the wrong rows or is refused |
| `add-a-rollup` | pre-aggregate a hot query |

## Install

```
git clone https://github.com/datahashi/agent-skills
# Claude Code: project-wide
mkdir -p .claude/skills && cp -r agent-skills/*/ .claude/skills/
# Cursor: point a rule at the SKILL.md files you want
```

Install the CLI from a release (`hashictl_<tag>_<os>_<arch>`) or with `go install github.com/datahashi/hashi/community/cmd/hashictl@latest`.

## The loop every skill uses

```
hashictl login --url <server> --email <you>     # once
hashictl model pull --dir model                 # copy the Draft
  ... edit model/*.yaml ...
hashictl validate --dir model                   # no write
hashictl diff --dir model
hashictl propose --dir model --title "..." --summary "..."
```

License: Apache-2.0 (see `LICENSE`).
