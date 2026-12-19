# my-skills

Reusable [Agent Skills](https://agentskills.io/specification) — folders of instructions, scripts, and resources that AI agents (GitHub Copilot, Claude Code, Codex, and other skills-compatible clients) load on demand.

## Skills

| Skill | Description |
| --- | --- |
| `dotnet-layered-cqrs-architecture` | .NET layered/ports-and-adapters + robust DDD + CQRS (MediatR) + EF Core/PostgreSQL + JWT + Testcontainers, Program/Startup host split, outbox/saga/event-sourcing/microservices options, K8s/S3/broker/IaC/CI-CD system blueprint. Includes runnable reference implementation. |
| `java-spring-layered-cqrs-architecture` | Java/Spring Boot sibling: Modulith events, Spring Data JPA/Flyway, Spring Security JWT, Testcontainers. Includes runnable reference implementation. |
| `java-quarkus-layered-cqrs-architecture` | Java/Quarkus sibling: Arc CDI + Reactive Messaging, Panache/Flyway, SmallRye JWT, DevServices. Includes runnable reference implementation. |
| `python-flask-layered-cqrs-architecture` | Python/Flask sibling: hand-rolled handlers, SQLAlchemy/Alembic, Flask-JWT-Extended, Testcontainers. Includes runnable reference implementation. |
| `typescript-nextjs-architecture` | TypeScript/React/Next.js frontend sibling (frontend-only): App Router composition split, hand-rolled mediator, TanStack Query/Zustand, Zod, MSW tests, offline-queue/saga/event-sourcing/micro-frontend options. No backend persistence/infra. |
| `typescript-angular-architecture` | TypeScript/Angular frontend sibling (frontend-only): standalone components + signals, bootstrapApplication/app.config composition split, hand-rolled mediator, HttpClient, Zod, HttpTestingController/MSW tests, offline-queue/saga/event-sourcing/micro-frontend options. No backend persistence/infra. |

Copy-paste prompts for tools without skill loading live in `prompts/`.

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
