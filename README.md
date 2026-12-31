# WKK Project Standard (WPS)

A practical, tool-independent standard for building and maintaining software, AI, and automation projects with consistent engineering quality.

WPS works with single-agent and multi-agent workflows, and can be used with any coding assistant or development environment.

## Start here

1. Read [STANDARD.md](STANDARD.md) to understand the principles and project lifecycle.
2. Copy the six files in [templates/](templates/) into a new project.
3. Adapt the documents to the project's actual scope; keep them concise.
4. Follow the [project initialization checklist](checklists/project-init.md), then the code-review and release checklists in [checklists/](checklists/).
5. Use the [AI project kickoff prompt](prompts/project-kickoff.md) with your preferred coding assistant.
6. Keep [TASKS.md](templates/TASKS.md) current as work progresses.

## Core project documents

| File | Purpose |
|---|---|
| `AGENTS.md` | Instructions and operating rules for AI agents and contributors |
| `README.md` | Human-facing overview, setup, and usage |
| `PRODUCT.md` | Problem, users, requirements, features, and roadmap |
| `ARCHITECTURE.md` | System structure, data, APIs, security, and integrations |
| `DEVELOPMENT.md` | Coding, Git, testing, CI/CD, and deployment practices |
| `TASKS.md` | Priorities, progress, blockers, and next actions |

## Principles

- **Tool-independent:** rules describe outcomes and workflows, not a specific AI product.
- **Human-owned:** people remain accountable for product direction and consequential decisions.
- **Evidence-based:** inspect the repository and verify claims; do not invent requirements or results.
- **Incremental:** prefer small, reviewable changes over broad rewrites.
- **Secure by default:** protect secrets, user data, and production systems.
- **Minimal documentation:** document what helps people build, operate, and maintain the project.

## Project lifecycle

Discovery → Planning → Design → Implementation → Verification → Release → Maintenance.

Use the approval gates in `STANDARD.md` for risky or irreversible work, including destructive database changes, security/authentication changes, major architecture changes, and expensive external operations.

## Repository layout

- `STANDARD.md` — the WPS standard and lifecycle.
- `AGENTS.md` — instructions for contributors working on this standard repository.
- `templates/` — the six reusable project-document templates.
- `checklists/` — practical project initialization, review, and release checklists.
- `prompts/` — reusable prompts for AI-assisted project planning and kickoff.
- `examples/` — an example showing how to apply the standard.

## Versioning

WPS uses semantic versioning:
- **Major:** incompatible changes to the standard.
- **Minor:** backward-compatible additions or substantial new guidance.
- **Patch:** clarifications, corrections, and small improvements.

See [STANDARD.md](STANDARD.md) for the complete standard.
