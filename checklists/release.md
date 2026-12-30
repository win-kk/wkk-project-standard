# Release Checklist

## Before release
- [ ] Release scope and version are confirmed.
- [ ] Acceptance criteria are met.
- [ ] Tests, lint, type checks, and build pass.
- [ ] Security-sensitive changes are reviewed.
- [ ] Database migrations and data compatibility are reviewed.
- [ ] Environment variables and secrets are configured securely.
- [ ] Backup and rollback plans are ready.
- [ ] Documentation and release notes are updated.

## Deployment
- [ ] Required approval is obtained.
- [ ] Deploy using the documented process.
- [ ] Run smoke tests on the deployed version.
- [ ] Check logs, errors, and key metrics.
- [ ] Confirm critical user journeys work.

## After release
- [ ] Communicate release and known issues.
- [ ] Monitor stability and costs.
- [ ] Record incidents and follow-up tasks.
- [ ] Update `TASKS.md` and project status.

## Rollback
- [ ] Roll back if release health is unacceptable.
- [ ] Verify service recovery.
- [ ] Preserve relevant logs and incident context.
- [ ] Document cause and prevention actions.