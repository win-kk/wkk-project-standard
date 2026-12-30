# Development Guide

## 1. Environment
- Runtime/language versions: [Versions]
- Required tools: [Tools]
- Supported operating systems: [Platforms]

## 2. Setup
[Verified clone, install, and configuration steps. Link to README for quick start.]

## 3. Project conventions
- Formatting/linting: [Tools and rules]
- Naming: [Conventions]
- Error handling: [Approach]
- Logging: [Approach]
- Dependencies: [Selection and update policy]

## 4. Git workflow
- Branch strategy: [Strategy]
- Commit format: [Convention]
- Pull request requirements: [Review and checks]
- Never commit secrets, generated artifacts, or local environment files.

## 5. Testing
| Test level | Tool/command | Required for |
|---|---|---|
| Unit | [Command] | [Changes] |
| Integration | [Command] | [Changes] |
| End-to-end | [Command] | [Changes] |

## 6. Quality checks
[Document lint, type checking, static analysis, accessibility, and security scans.]

## 7. CI/CD
[Describe pipelines, required checks, environments, and release approvals.]

## 8. Configuration and secrets
- Keep a safe `.env.example`.
- Store real secrets in an approved secret manager.
- Rotate exposed credentials immediately.
- Document configuration without recording secret values.

## 9. Database and migrations
[Explain migration creation, review, backup, rollback, and production approval.]

## 10. Deployment and rollback
[Document verified deployment steps, smoke tests, monitoring, and rollback.]

## 11. Troubleshooting
| Symptom | Likely cause | Resolution |
|---|---|---|
| [Symptom] | [Cause] | [Fix]