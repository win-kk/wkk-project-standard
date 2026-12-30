# WKK Project Standard

**Version:** 1.0.0  
**Status:** Initial release  
**Scope:** Software, web applications, SaaS, AI agents, automation, APIs, blockchain, data systems, and developer tools.

## 1. Purpose

WPS provides a repeatable way to discover, plan, design, build, verify, release, and maintain projects. It is tool-independent and supports both single-agent and multi-agent development.

WPS is a baseline, not bureaucracy. Scale the depth of documentation and process to project risk and complexity.

## 2. Core principles

1. **Outcome first:** understand the problem and define observable success before implementation.
2. **Human ownership:** humans own product direction, approvals, and consequential decisions.
3. **Evidence over assumptions:** inspect source, configuration, data models, and runtime behavior before making claims.
4. **Small changes:** work in focused, reviewable increments.
5. **Security and privacy by default:** minimize access, protect secrets, validate inputs, and consider data exposure.
6. **Maintainability:** optimize for clarity, testability, and future change, not cleverness.
7. **Tool independence:** use any compatible editor, agent, model, framework, or platform.
8. **Right-sized process:** add documentation and controls when complexity or risk justifies them.

## 3. Standard project documents

Every project should start with these six documents:

| Document | Responsibility |
|---|---|
| `AGENTS.md` | Working instructions for AI agents and contributors |
| `README.md` | Project overview, setup, usage, and contribution entry point |
| `PRODUCT.md` | Problem, target users, goals, requirements, and roadmap |
| `ARCHITECTURE.md` | Components, data, interfaces, security, and integrations |
| `DEVELOPMENT.md` | Coding conventions, Git, tests, CI/CD, and deployment |
| `TASKS.md` | Current priorities, status, blockers, and next actions |

For a small project, these can be short. Do not create empty documents just to satisfy a checklist. For a larger project, add focused specifications, operational runbooks, threat models, or Architecture Decision Records (ADRs) when needed.

## 4. Lifecycle

### 4.1 Discovery
- Identify the problem, affected users, and current alternatives.
- Separate verified facts from assumptions.
- Record constraints, risks, and unknowns.
- Define measurable outcomes and acceptance criteria.

### 4.2 Planning
- Prioritize the smallest useful release.
- Break work into tasks with clear outcomes and dependencies.
- Identify technical, security, data, and operational risks.
- Choose an approach that fits the requirements rather than defaulting to a fashionable tool.

### 4.3 Design
- Define the system boundaries, components, data flow, and interfaces.
- Consider failure modes, privacy, accessibility, and maintainability.
- Record consequential or difficult-to-reverse decisions.
- Review the design before implementation when the change is substantial.

### 4.4 Implementation
- Inspect the existing project before editing.
- Follow local conventions and established architecture.
- Implement in small, coherent changes.
- Avoid unrelated refactors and unnecessary dependencies.
- Keep secrets out of source control and logs.
- Update documentation when behavior or setup changes.

### 4.5 Verification
- Run relevant automated tests, static checks, and builds.
- Test important user journeys and failure cases.
- Review security-sensitive paths and data access.
- Verify the actual result; never claim a check passed if it was not run.
- Record known limitations and unresolved issues.

### 4.6 Release
- Confirm acceptance criteria and release checklist.
- Review migrations, configuration, secrets, and rollback options.
- Communicate changes and known risks.
- Deploy through the project's approved process.

### 4.7 Maintenance
- Monitor reliability, errors, costs, and user feedback where applicable.
- Fix defects and dependency vulnerabilities.
- Keep docs and tasks current.
- Revisit assumptions and architecture when evidence changes.

## 5. AI agent operating protocol

All agents and AI-assisted contributors must:

1. Read repository instructions and relevant project documents before acting.
2. Inspect the relevant code, tests, configuration, and history before proposing edits.
3. Restate the task internally as a concrete outcome and acceptance criteria.
4. Ask a concise clarification when a missing fact materially affects correctness; otherwise state reasonable assumptions.
5. Plan substantial or multi-file work before implementation.
6. Work within the existing architecture unless an approved change is required.
7. Never fabricate files, APIs, credentials, test results, or successful deployments.
8. Never expose secrets or copy sensitive user data into unrelated contexts.
9. Run the most relevant verification available and report exact commands/results.
10. Summarize changed files, behavior, tests, risks, and remaining work.

### Single-agent workflow
One agent may perform discovery, planning, implementation, and verification, but should keep these stages distinct and review its own changes before reporting completion.

### Multi-agent workflow
- Assign one clear owner/coordinator for the task.
- Give each agent a bounded responsibility and explicit output.
- Define shared interfaces and file ownership before parallel edits.
- Avoid concurrent edits to the same files unless coordinated.
- Require integration and verification by the owner.
- Treat agent output as unverified until reviewed and tested.

## 6. Approval gates

Human approval is required before:
- Destructive or irreversible database/data operations.
- Changes to authentication, authorization, security boundaries, or privacy policy.
- Major architecture or platform changes with broad impact.
- Production deployments or migrations that could cause downtime or data loss, unless explicitly pre-authorized.
- Actions that incur material cost, send external communications, or affect real users.
- Deleting important data, files, or project capabilities.

Normal low-risk implementation, tests, documentation, and reversible local changes may proceed autonomously within the task scope.

## 7. Quality baseline

A change is ready when:
- It meets the stated acceptance criteria.
- It follows project conventions and architecture.
- Relevant tests/checks pass, or failures are explicitly documented.
- Errors and edge cases are handled appropriately.
- Security and privacy implications are considered.
- Documentation is updated where necessary.
- The diff is focused and understandable.

## 8. Task management

Keep `TASKS.md` actionable. Each task should have an outcome, status, and any important dependency or blocker. Prefer small tasks that can be verified independently. Remove or archive completed work rather than leaving stale priorities at the top.

## 9. Documentation rules

- Write for the next developer, operator, or agent.
- Prefer concise examples and explicit commands.
- Mark assumptions and placeholders clearly.
- Keep one source of truth for each decision.
- Link related documents rather than duplicating long sections.
- Date time-sensitive operational details and review them periodically.

## 10. Tailoring

A project may adapt WPS to its domain, regulatory needs, team size, and risk profile. Record meaningful deviations in the project documentation. Do not weaken security or approval requirements without an explicit, justified decision.

## 11. Definition of done

Work is done only when the requested outcome is implemented, verified to the extent possible, documented where necessary, and reported honestly with remaining limitations.