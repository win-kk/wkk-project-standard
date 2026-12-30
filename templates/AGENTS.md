# Agent Instructions

## Project context
Read `README.md`, `PRODUCT.md`, `ARCHITECTURE.md`, and `DEVELOPMENT.md` before making changes relevant to them.

## Mission
[Describe the product and the agent's responsibility.]

## Operating rules
- Inspect existing code and conventions before editing.
- Confirm requirements and acceptance criteria.
- Plan substantial changes and split them into small tasks.
- Preserve architecture unless a change is approved.
- Keep changes focused and avoid unnecessary dependencies.
- Protect secrets, credentials, and user data.
- Do not fabricate results or claim unrun tests passed.
- Update affected documentation.

## Approval required
- [List project-specific risky or irreversible actions.]
- Destructive data changes, security/authentication changes, major architecture changes, and costly external actions require approval unless explicitly pre-authorized.

## Verification and reporting
Run relevant tests, linting, type checks, and builds. Report changed files, behavior, commands and outcomes, known issues, and next steps.