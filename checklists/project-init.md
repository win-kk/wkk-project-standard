# Project Initialization Checklist

Use this checklist when creating a project from the WKK Project Standard (WPS) template. Scale the depth to the project's size and risk; do not add process that does not improve the outcome.

## 1. Define the project

- [ ] Write a short problem statement.
- [ ] Identify target users and their main needs.
- [ ] Define the intended outcome and how success will be measured.
- [ ] Record scope, non-goals, constraints, and known assumptions.
- [ ] Identify legal, privacy, security, accessibility, or safety concerns where relevant.

## 2. Create the repository

- [ ] Create a repository from the [WPS GitHub template](https://github.com/win-kk/wkk-project-standard/generate).
- [ ] Choose repository visibility and confirm who needs access.
- [ ] Add an appropriate license if one is required; do not blindly inherit a license without checking.
- [ ] Protect secrets: configure environment variables and provide a safe `.env.example` when needed.
- [ ] Check the default branch, Git ignore rules, and repository permissions.

## 3. Establish project documentation

- [ ] Add and tailor `AGENTS.md` with project-specific working rules.
- [ ] Complete `README.md` with purpose, prerequisites, setup, and run instructions.
- [ ] Complete `PRODUCT.md` with users, requirements, scope, and acceptance criteria.
- [ ] Complete `ARCHITECTURE.md` with components, data, interfaces, and key technical decisions.
- [ ] Complete `DEVELOPMENT.md` with coding, branching, testing, CI/CD, and deployment practices.
- [ ] Complete `TASKS.md` with milestones, prioritized tasks, blockers, and next actions.
- [ ] Remove template placeholders that are not relevant; avoid copying fictional example details.

## 4. Choose the technical approach

- [ ] Select the stack based on requirements, team capability, cost, and operational needs.
- [ ] Identify major components and their responsibilities.
- [ ] Define data storage, API boundaries, and external integrations where applicable.
- [ ] Plan authentication, authorization, privacy, backups, and security controls where relevant.
- [ ] Record major decisions and alternatives when they will matter later.

## 5. Set up development and quality controls

- [ ] Document prerequisites and reproducible local setup.
- [ ] Add dependency and environment configuration.
- [ ] Configure formatting, linting, type checking, and tests appropriate to the stack.
- [ ] Add CI checks for the important quality gates.
- [ ] Define branch, commit, pull-request, and code-review practices.
- [ ] Confirm the application can be built and run from a clean checkout.

## 6. Configure AI-assisted development

- [ ] Give the AI assistant the project kickoff prompt in `prompts/project-kickoff.md`.
- [ ] Ensure agents read `AGENTS.md` before acting.
- [ ] For multi-agent work, appoint one coordinator and define non-overlapping task and file ownership.
- [ ] Define how agents communicate, integrate changes, and verify completed work.
- [ ] Confirm approval gates for destructive, security-sensitive, costly, or production-impacting actions.

## 7. Prepare the first milestone

- [ ] Define a small end-to-end first milestone.
- [ ] Break it into tasks with clear acceptance criteria.
- [ ] Identify dependencies and the riskiest assumptions.
- [ ] Prioritize a thin working path over broad unfinished scaffolding.
- [ ] Review the plan with the project owner before substantial implementation.

## 8. Ready-to-build review

- [ ] A new contributor can understand the project from the README.
- [ ] Setup instructions are accurate and have been tested where possible.
- [ ] Requirements and non-goals are clear enough to guide implementation.
- [ ] Architecture and key risks are documented at an appropriate level.
- [ ] Quality checks and approval gates are defined.
- [ ] TASKS.md identifies the next actionable work.

**Exit condition:** Start implementation when the problem, first milestone, ownership, and acceptance criteria are sufficiently clear. Not every checklist item applies to every project; mark irrelevant items as not applicable rather than inventing work.
