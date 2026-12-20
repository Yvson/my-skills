# my-skills

Reusable [Agent Skills](https://agentskills.io/specification) — folders of instructions, scripts, and resources that AI agents (GitHub Copilot, Claude Code, Codex, and other skills-compatible clients) load on demand.

## Software Architecture Skills

Ecosystem blueprints (layered/ports-and-adapters + robust DDD + CQRS, with outbox/saga/event-sourcing/microservices options and a K8s/S3/broker/IaC/CI-CD system blueprint) plus cross-cutting architecture guides.

| Skill | Description |
| --- | --- |
| `clean-architecture-decision-guide` | Cross-cutting decision guide: layered vs hexagonal vs onion vs CQRS-lite, DDD depth, distribution depth, monolith vs microservices — with decision questions, matrix, anti-patterns, and ADR template. |
| `microservices-architecture` | Cross-cutting microservices blueprint: bounded-context decomposition, database-per-service, gateway/discovery, sync vs async communication, outbox/saga, resilience, observability, K8s/GitOps deployment, strangler-fig migration. |
| `event-driven-architecture` | Cross-cutting EDA blueprint: domain vs integration events, transactional outbox, idempotent consumers/dedupe, event sourcing with projections/upcasters, saga orchestration vs choreography, ordering, DLQ. |
| `dotnet-layered-cqrs-architecture` | .NET layered/ports-and-adapters + robust DDD + CQRS (MediatR) + EF Core/PostgreSQL + JWT + Testcontainers, Program/Startup host split, outbox/saga/event-sourcing/microservices options, K8s/S3/broker/IaC/CI-CD system blueprint. Includes runnable reference implementation. |
| `java-spring-layered-cqrs-architecture` | Java/Spring Boot sibling: Modulith events, Spring Data JPA/Flyway, Spring Security JWT, Testcontainers. Includes runnable reference implementation. |
| `java-quarkus-layered-cqrs-architecture` | Java/Quarkus sibling: Arc CDI + Reactive Messaging, Panache/Flyway, SmallRye JWT, DevServices. Includes runnable reference implementation. |
| `kotlin-spring-layered-cqrs-architecture` | Kotlin/Spring Boot sibling: coroutines, Spring Data JPA/Flyway, Modulith events, Testcontainers. |
| `python-flask-layered-cqrs-architecture` | Python/Flask sibling: hand-rolled handlers, SQLAlchemy/Alembic, Flask-JWT-Extended, Testcontainers. Includes runnable reference implementation. |
| `python-fastapi-layered-cqrs-architecture` | Python/FastAPI sibling: async handlers, SQLAlchemy/Alembic, Pydantic, JWT, Testcontainers. |
| `go-layered-cqrs-architecture` | Go sibling: hand-rolled mediator, sqlc/GORM over PostgreSQL, JWT, Testcontainers, main/composition split. |
| `go-gin-layered-cqrs-architecture` | Go/Gin sibling: Gin adapters, hand-rolled mediator, GORM/sqlc, JWT, Testcontainers. |
| `rust-layered-cqrs-architecture` | Rust sibling: hand-rolled mediator, sqlx/Diesel over PostgreSQL, JWT, Testcontainers. |
| `rust-axum-layered-cqrs-architecture` | Rust/Axum sibling: Axum adapters, tower middleware, sqlx, JWT, Testcontainers. |
| `typescript-node-layered-cqrs-architecture` | TypeScript/Node.js backend sibling: hand-rolled mediator, Prisma/Drizzle, Zod, JWT, Testcontainers. |
| `node-express-layered-cqrs-architecture` | Node.js/Express sibling: Express adapters, hand-rolled mediator, ORM over PostgreSQL, JWT, Testcontainers. |
| `typescript-nestjs-layered-cqrs-architecture` | TypeScript/NestJS sibling: Nest modules as composition root, CQRS module, Prisma/TypeORM, JWT, Testcontainers. |
| `php-laravel-layered-cqrs-architecture` | PHP/Laravel sibling: Eloquent, queues/events, Sanctum JWT, Pest/PHPUnit, Testcontainers. |
| `typescript-nextjs-architecture` | TypeScript/React/Next.js frontend sibling (frontend-only): App Router composition split, hand-rolled mediator, TanStack Query/Zustand, Zod, MSW tests, offline-queue/saga/event-sourcing/micro-frontend options. No backend persistence/infra. |
| `typescript-angular-architecture` | TypeScript/Angular frontend sibling (frontend-only): standalone components + signals, bootstrapApplication/app.config composition split, hand-rolled mediator, HttpClient, Zod, HttpTestingController/MSW tests, offline-queue/saga/event-sourcing/micro-frontend options. No backend persistence/infra. |

### Daily developer skills

Short, single-purpose skills for everyday writing and communication tasks. Each outputs paste-ready Markdown (or the requested artifact) with no preamble.

| Skill | Description |
| --- | --- |
| `github-issue-markdown` | GitHub issue body in Markdown (`## Problem` / `## Solution` / acceptance criteria) from a bug, feature, or task description. |
| `answer-to-markdown` | Convert the last answer (or pasted text) into clean standalone Markdown with headings, tables, and tagged code blocks. |
| `changelog-pr-summary` | Summarize the branch diff in Keep a Changelog 1.1.0 format for a PR comment or `CHANGELOG.md`. |
| `session-changes-summary` | Summarize all changes made in the current session (done/changed/verified/next) as a Kanban issue comment. |
| `standup-update` | Daily standup message (yesterday/today/blockers) from session work or recent commits. |
| `pr-description` | Full PR body (summary, changes, testing, checklist) from the branch diff. |
| `code-review-comment` | Review feedback ordered by severity (blocking/should-fix/nit) with `path:line` references and concrete fixes. |
| `commit-message` | Conventional Commit message from the staged/unstaged diff, matching repo style. |
| `commit-and-push` | Full stage-commit-push flow: safety checks, repo-matching message, push, verification. |
| `release-notes` | Release notes for a version from git history between tags, with breaking-change upgrade notes. |
| `adr-writer` | Architecture Decision Record (context, decision, alternatives, consequences). |
| `postmortem-writer` | Blameless incident postmortem (timeline, impact, root cause, action items). |
| `rca-writer` | Root-cause analysis (5 Whys) ending in corrective/preventive actions. |
| `task-breakdown` | Ordered Kanban-ready task list with dependencies, done-when criteria, and estimates. |
| `estimation-notes` | Estimation notes with scope in/out, breakdown, risks, and confidence. |
| `weekly-report` | Weekly status report (highlights, shipped, in progress, blockers, next week). |
| `one-on-one-notes` | 1:1 talking points (wins, challenges, feedback, growth, topics to raise). |
| `retro-facilitator` | Retrospective (went well / to improve / owned action items) with carry-over check. |
| `rfc-writer` | RFC proposing a significant change (motivation, proposal, alternatives, rollout, open questions). |
| `runbook-writer` | Operational runbook (trigger, prerequisites, procedure, verification, rollback, escalation). |
| `onboarding-guide` | Developer onboarding guide (setup, architecture tour, first tasks, where to ask). |
| `decision-log` | Lightweight append-only decision log entries (decision, context, consequences). |
| `handoff-notes` | Handoff notes for the next developer/session (state, done, next steps, gotchas). |
| `bug-report-writer` | Complete bug report (environment, repro steps, expected vs actual, evidence). |
| `feature-request-writer` | Feature request (problem, proposed solution, alternatives, out of scope). |
| `repro-steps-writer` | Minimal deterministic reproduction steps with preconditions and expected/actual. |
| `debug-notes` | Resumable debugging notes (hypotheses tried, evidence, conclusion, next steps). |
| `test-plan-writer` | Test plan (scope, test types, cases, entry/exit criteria). |
| `test-case-writer` | Individual executable test cases (preconditions, steps, expected results, priority). |
| `readme-writer` | Project README (quickstart, usage, configuration, development, troubleshooting) grounded in the repo. |
| `api-docs-writer` | API endpoint docs (auth, params, request/response examples, error tables) from code/spec. |
| `changelog-entry` | Single Keep a Changelog entry for one change/PR/fix. |
| `migration-guide` | Upgrade/migration guide (breaking changes with before/after, steps, verification, rollback). |
| `faq-writer` | FAQ question/answer pairs in the asker's words. |
| `glossary-writer` | Project glossary in ubiquitous language (canonical term + aliases). |
| `meeting-notes` | Structured meeting notes (decisions, discussion, owned action items). |
| `action-items-tracker` | Living action-items list (open/blocked/done with owners and due dates). |
| `email-drafter` | Professional email (subject, purpose-first body, explicit call to action). |
| `slack-message` | Concise Slack/Teams message (announcement, question, or update patterns). |
| `escalation-message` | Escalation (impact, timeline, tried, explicit ask with deadline). |
| `threat-model-notes` | Lightweight STRIDE threat model (assets, boundaries, threats, mitigations). |
| `perf-investigation` | Performance investigation (baseline, hypotheses, measurements, before/after fixes). |
| `dependency-update-notes` | Dependency upgrade notes (why, breaking changes, steps, verification, rollback). |

### Linux user skills

Skills for regular Linux administration and daily terminal work. Each outputs exact commands with verification (and rollback where mutating), distro-aware where it matters.

| Skill | Description |
| --- | --- |
| `linux-command-explainer` | Explain a command/flags/pipeline part by part, with risks and safer alternatives. |
| `linux-troubleshooting` | Ordered diagnosis (read-only checks → likely causes → fix → verify/rollback). |
| `linux-disk-usage` | Find disk consumers (`df`/`du`/`lsof +L1`) and reclaim space in risk order. |
| `linux-process-manager` | Inspect processes, signal ladder (TERM→KILL), `renice`/`ionice` tuning. |
| `linux-network-diagnostics` | Layer-by-layer network isolation (link → IP → route → DNS → service). |
| `linux-service-manager` | systemd status/logs/control, failed units, timers, drop-in overrides. |
| `linux-user-admin` | Users/groups, sudo/wheel, lock/unlock, safe deletion. |
| `linux-permissions-helper` | `chmod`/`chown`/ACL fixes; `namei -l` blocker diagnosis, mode decoder. |
| `linux-package-manager` | apt/dnf/pacman/zypper install/update/search/remove with distro equivalents. |
| `linux-shell-scripting` | Safe bash scripts (`set -euo pipefail`, quoting, idempotent, `die()` errors). |
| `linux-cron-scheduler` | Cron/systemd-timer jobs with absolute paths, logging, and `flock` locking. |
| `linux-log-analyzer` | Filter `journalctl`/logs by time/severity/service and interpret findings. |
| `linux-backup-planner` | 3-2-1 backups (rsync/restic/Borg) with retention and mandatory restore tests. |
| `linux-file-search` | `find`/`fd`/`rg` by name/size/time/content, preview-before-delete. |
| `linux-text-processing` | `grep`/`sed`/`awk`/`jq` pipelines with stage breakdowns and examples. |
| `linux-ssh-helper` | Key setup, `~/.ssh/config`, tunnels, permissions, `-vvv` debugging. |
| `linux-firewall-helper` | ufw/firewalld/nftables rules with lockout-safe enable procedure. |
| `linux-disk-partitioning` | GPT/LVM partitioning, formatting, mounting, UUID-based `fstab`. |
| `linux-boot-recovery` | Boot-stage diagnosis, live-USB chroot repair, GRUB reinstall, `fsck` safety. |
| `linux-performance-tuner` | Measured `sysctl`/scheduler tuning, one knob at a time, with rollback. |
| `linux-security-hardening` | SSH/firewall/fail2ban/audit hardening in risk order, lockout-safe. |
| `linux-update-maintainer` | Safe upgrades, kernel cleanup, reboot-required checks, unattended updates. |
| `linux-dotfiles-manager` | Bare-repo dotfiles with install script and secrets exclusion. |
| `linux-terminal-customizer` | Prompt/colors/tmux customization per shell, backup + revert. |
| `linux-aliases-cheatsheet` | Grouped shell aliases/functions with safety wrappers. |
| `linux-env-manager` | Env vars by scope (session/profile/direnv/systemd) with secrets hygiene. |
| `linux-container-helper` | Docker/Podman inspect/logs/exec/compose and safe cleanup. |
| `linux-virtualization-helper` | libvirt/KVM lifecycle, snapshots, console access (VirtualBox noted). |
| `linux-monitoring-helper` | Golden-signal health checks with thresholds and lightweight alerting. |
| `linux-troubleshooting-report` | Ticket-ready report (checks table, root cause, fix, verification, prevention). |

### Code, quality & career skills

Skills for understanding code, generating artifacts, Git workflows, quality/security audits, and career communication.

| Skill | Description |
| --- | --- |
| `explain-this-code` | Explain a snippet/function/file: purpose, flow, key parts, side effects, gotchas. |
| `stack-trace-explainer` | Decode a crash: exception, failing frame, call chain, likely cause, fix direction. |
| `unit-test-writer` | Unit tests for existing code in the project's framework/style (happy/edge/error paths). |
| `regex-explainer` | Token-by-token regex breakdown with match examples and pitfalls. |
| `regex-builder` | Build a regex from a description, with breakdown and test table. |
| `sql-query-writer` | Write/explain SQL for a question and schema, dialect-aware, parameterized. |
| `dockerfile-writer` | Production Dockerfile (multi-stage, pinned, non-root, healthcheck). |
| `ci-workflow-writer` | CI workflow (GitHub Actions) with caching and least-privilege permissions. |
| `mermaid-diagram-writer` | Mermaid flowchart/sequence/ER/state/class diagrams from descriptions or code. |
| `git-conflict-resolver` | Resolve merge/rebase conflicts: both sides explained, markers removed, verified. |
| `git-bisect-helper` | `git bisect` plan (verified bounds, automated test script, interpretation). |
| `prompt-writer` | Reusable prompts (role, context, task, rules, output format, example). |
| `skill-writer` | Create new Agent Skills in this repo's format with quality checks. |
| `codebase-tour` | Repo map: entry points, layers, one traced request, where things live. |
| `refactor-planner` | Behavior-preserving refactor in small green steps with rollback. |
| `dependency-audit` | Vulnerable/outdated/abandoned dependency triage with upgrade actions. |
| `meeting-agenda-writer` | Meeting agenda (goal, timed topics, pre-reads, decisions needed). |
| `stakeholder-update` | Non-technical progress update (bottom line, impact, decisions needed). |
| `performance-review-writer` | Evidence-based self-review (accomplishments, growth areas, goals). |
| `feedback-message-writer` | Constructive feedback via situation-behavior-impact-request. |
| `interview-prep` | Interview prep (likely questions, STAR stories, questions to ask, study plan). |
| `summarizer` | TL;DR + key points + decisions/actions/caveats from long material. |
| `daily-planner` | Prioritized day plan (top 3, time blocks, quick wins, deferrals). |
| `instructions-writer` | Agent instruction files (AGENTS.md / .github/instructions) with scoped rules. |
| `release-checklist` | Go/no-go release checklist (pre-release, publish, verify, rollback). |
| `secret-scan-checklist` | Repo secret scan (gitleaks/trufflehog) with rotate-first remediation. |
| `accessibility-audit` | WCAG 2.2 AA audit with criterion-cited findings and manual-check gaps. |
| `tech-debt-tracker` | Tech debt catalog (cost of delay, interest, payoff effort, priority). |
| `study-plan-writer` | Study plan in prerequisite order with checkpoints and time budget. |
| `expense-report-writer` | Itemized expense report with exact totals and business purposes. |

### Repo hygiene, product & content skills

Skills for repo setup files, naming/docs polish, product planning, vendor/cost decisions, and incident/content communication.

| Skill | Description |
| --- | --- |
| `gitignore-writer` | Stack-accurate `.gitignore` (secrets first) grounded in the actual repo. |
| `env-example-writer` | `.env.example` derived from code reads with safe dummy values. |
| `license-picker` | License recommendation (MIT/Apache/GPL/proprietary) from project goals. |
| `contributing-guide-writer` | `CONTRIBUTING.md` (setup, workflow, style, testing, review expectations). |
| `code-of-conduct-writer` | Contributor Covenant `CODE_OF_CONDUCT.md` with enforcement contacts. |
| `changelog-initializer` | Bootstrap `CHANGELOG.md` (Keep a Changelog), backfilled from git tags only. |
| `semver-advisor` | Next-version decision (major/minor/patch) per change with bump steps. |
| `api-versioning-advisor` | API versioning strategy (URI/header/media-type) + deprecation lifecycle. |
| `error-message-writer` | User-facing errors (what/why/next) without leaking internals. |
| `log-message-writer` | Structured log lines (level, event, fields, correlation ID, no PII). |
| `naming-advisor` | Names for code/concepts in ubiquitous language and repo conventions. |
| `comment-writer` | Why-comments (constraints, workarounds); deletes restating comments. |
| `docstring-writer` | Docstrings/JSDoc/XML docs in the language's native convention. |
| `user-story-writer` | User stories (As a… I want… so that…) with acceptance criteria. |
| `acceptance-criteria-writer` | Testable Given/When/Then or checklist criteria per story. |
| `scope-creep-detector` | Request vs original scope diff with priced additions and verdict. |
| `decision-matrix-writer` | Weighted decision matrix with evidence-scored cells and sensitivity note. |
| `vendor-evaluation` | Vendor/tool comparison (fit, total cost, lock-in, exit plan). |
| `cost-estimation-notes` | Cloud/infra cost ranges with assumptions, drivers, and sensitivity. |
| `incident-communication-writer` | Status-page incident updates (impact, status, next-update time). |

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
