# Agent Skills Index

Searchable catalog of the 777 Cursor agent skills under `~/.agents/skills`.

Built with [Orchestrate](https://github.com/cursor/plugins/tree/main/orchestrate): eight parallel cloud workers each own a name-prefix slice, a merge worker combines them, and a verifier checks completeness.

## Outputs

- `skills-index.json` — machine-readable index (name, description, path, prefix)
- `SKILLS_INDEX.md` — human-readable grouped catalog

## Orchestrate workspace

Plan and state live in `.orchestrate/skills-catalog/`.

```bash
export PATH="$HOME/.bun/bin:$PATH"
ORCH="$HOME/.cursor/plugins/cache/cursor-public/orchestrate/cfd81b3961ef5fddc90e9f2994fa1c87cd454e61/skills/orchestrate/scripts"
WS="/Users/eddie/Projects/agent-skills-index/.orchestrate/skills-catalog"

bun "$ORCH/cli.ts" tree "$WS"
bun "$ORCH/cli.ts" status "$WS"
bun "$ORCH/cli.ts" kickoff "Catalog all 777 agent skills under ~/.agents/skills into skills-index.json and SKILLS_INDEX.md" --repo https://github.com/jackcooperyc/agent-skills-index
```
