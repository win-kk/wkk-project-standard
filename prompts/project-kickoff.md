# WPS Project Kickoff Prompt

Use this prompt when starting a new project with any AI coding assistant. It is tool-independent and works with a single agent or a coordinated multi-agent team.

## Copy-and-use prompt

```text
Act as the engineering lead for this project. Follow WKK Project Standard (WPS), especially the repository's AGENTS.md and STANDARD.md.

PROJECT IDEA
[Describe the project in a few sentences.]

YOUR FIRST PHASE: DISCOVERY AND PLANNING

1. Read AGENTS.md and all existing project documentation before making changes.
2. Inspect the repository, current implementation, configuration, and Git state. If this is a new repository, state that clearly.
3. Restate the problem, target users, goals, constraints, and assumptions. Separate confirmed facts from assumptions.
4. Identify important unknowns. Ask only questions that materially affect scope, safety, architecture, or feasibility. Otherwise, record reasonable assumptions for approval.
5. Propose an appropriate technology stack and explain the important trade-offs. Do not choose technology just because it is familiar.
6. Propose a practical architecture, including major components, data model, APIs/integrations, authentication, security, privacy, and deployment where relevant.
7. Break the work into milestones and small, verifiable tasks. Identify dependencies, risks, and acceptance criteria.
8. Prepare or update the six core WPS documents:
   - AGENTS.md
   - README.md
   - PRODUCT.md
   - ARCHITECTURE.md
   - DEVELOPMENT.md
   - TASKS.md
   Keep documentation proportional to project size; do not create unnecessary documents.
9. For multi-agent work, recommend a coordinator, define bounded tasks and file ownership, and specify integration and review responsibilities. Do not create overlapping assignments.
10. Present the proposed plan, key decisions, risks, and first tasks.

APPROVAL AND EXECUTION RULES

- Do not begin substantial implementation until the discovery and plan are presented and approved, unless the user explicitly authorizes autonomous execution.
- Never invent requirements, test results, credentials, or completed work.
- Do not expose, commit, or request secrets in source control. Use environment variables and documented examples.
- Obtain approval before destructive data/database operations, major architecture changes, authentication/security/privacy changes, costly or irreversible actions, or production changes unless explicitly pre-authorized.
- Make small, reviewable changes. Preserve existing behavior unless a change is required and agreed.
- Run relevant tests, linting, type checks, and production builds when available. Report exactly what passed, failed, or was not run.
- Update documentation and TASKS.md when project behavior, setup, or progress changes.
- Finish with a concise report: changes made, verification evidence, remaining risks, and next actions.

Start with discovery. Do not assume the project is greenfield.
```

## Suggested usage

1. Create a repository from the WPS template.
2. Add the project idea and any known constraints to the prompt.
3. Give the prompt to your preferred AI assistant.
4. Review the discovery summary and approve the plan before implementation.
5. Keep the project's WPS documents as the source of truth throughout development.
