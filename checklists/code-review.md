# Code Review Checklist

## Correctness
- [ ] Change meets requirements and acceptance criteria.
- [ ] Edge cases and failure paths are handled.
- [ ] No unrelated behavior was changed.
- [ ] Errors are actionable and do not leak sensitive details.

## Design and maintainability
- [ ] Fits existing architecture and conventions.
- [ ] Names and abstractions are understandable.
- [ ] Complexity and dependencies are justified.
- [ ] Documentation is updated where needed.

## Security and privacy
- [ ] Inputs and permissions are validated.
- [ ] Secrets and sensitive data are protected.
- [ ] Authorization is enforced server-side where applicable.
- [ ] Logs do not expose credentials or unnecessary personal data.
- [ ] Destructive actions have safeguards and approval.

## Verification
- [ ] Relevant tests were run.
- [ ] Lint/type/build checks were run where applicable.
- [ ] Test results are accurately reported.
- [ ] Known limitations are documented.

## Review outcome
- [ ] Approve
- [ ] Request changes
- [ ] Discuss before merge