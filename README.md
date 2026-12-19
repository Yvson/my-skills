# my-skills

Reusable [Agent Skills](https://agentskills.io/specification) — folders of instructions, scripts, and resources that AI agents (GitHub Copilot, Claude Code, Codex, and other skills-compatible clients) load on demand.

## Skills

| Skill | Description |
| --- | --- |
| _None yet_ | Add a folder under `skills/` containing a `SKILL.md` file. |

## Install

With [GitHub CLI](https://cli.github.com/) 2.90.0 or later:

```bash
# Search by topic
gh skill search TOPIC

# Preview a skill before installing (recommended)
gh skill preview Yvson/my-skills SKILL-NAME

# Install a skill
gh skill install Yvson/my-skills SKILL-NAME

# Install a specific version
gh skill install Yvson/my-skills SKILL-NAME@v1.0.0
```

Manual install: copy a skill folder into `.github/skills/` (project scope) or `~/.copilot/skills/` / `~/.agents/skills/` (personal scope).

> [!WARNING]
> Skills are not verified by GitHub and may contain prompt injections or malicious scripts. Always inspect a skill with `gh skill preview` before installing.

## Adding a skill

Each skill is a directory under `skills/` with a `SKILL.md` file:

```text
skills/
└── my-skill/
    ├── SKILL.md          # required: YAML frontmatter + instructions
    ├── scripts/          # optional: executable code
    ├── references/       # optional: documentation loaded on demand
    └── assets/           # optional: templates and resources
```

`SKILL.md` frontmatter requires `name` (must match the folder, lowercase-hyphenated) and `description` (what it does and when to use it).

Validate before publishing:

```bash
gh skill publish --dry-run
gh skill publish
```

## License

MIT — see [LICENSE](LICENSE).
