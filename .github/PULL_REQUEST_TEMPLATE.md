## Related issue

Closes #
Refs #

## Summary of changes

<!-- What changed and why? Keep it concise but enough for a reviewer to understand the decision. -->

## Scope / team

- Owning team: <!-- backend / frontend / database / cross-team -->
- [ ] Backend change
- [ ] Frontend change
- [ ] Database schema / migration / constraint / index / routine change
- [ ] API contract change
- [ ] Docker / CI / repository change
- [ ] Documentation only

## Testing information

<!-- What did you run and what happened? Paste commands/results or link evidence.
     Once CI is active, list the required checks that passed. Before CI exists, attach local evidence. -->

- [ ] Unit tests
- [ ] Integration / database tests (real database)
- [ ] Concurrency / idempotency tests (if booking, wallet, cancellation, refund or escrow affected)
- [ ] Frontend component/build/manual check (if UI affected)
- [ ] Migration from empty database + seed check (if schema affected)
- [ ] Manual verification steps (describe)
- Relevant §24 scenarios checked: <!-- D1–D12 from docs/testing/testing-strategy.md, or "n/a" -->
- Evidence: <!-- commands, output summary, screenshots/recordings for UI -->

## Documentation updates

- [ ] Not needed (explain why)
- [ ] Updated requirements / business rules / traceability
- [ ] Updated API contract / error codes
- [ ] Updated ERD / data dictionary / normalization / index / transaction docs
- [ ] Updated decision record or open-question resolution log
- [ ] Updated setup/run instructions
- [ ] Updated roadmap/issues

Notes:

## Potential risks

<!-- Backward compatibility, migration/rollback plan, performance impact, security/authorization impact,
     data integrity risks, impact on other teams, known limitations or follow-up issues. -->

- Risk:
- Mitigation / rollback:
- Follow-up issue(s):

## Reviewer checklist

- [ ] Linked issue and `FR`/`BR`/`OQ` references are present and the change stays in scope.
- [ ] Acceptance criteria are met and evidence is attached.
- [ ] Linked Issue has at least one Team label, one Type label and one Priority label; its Status is tracked on the StayBook Project Board (not via labels).
- [ ] Author did not self-approve; at least one approval from another team member is present; relevant team members reviewed multi-team changes.
- [ ] Business rules are enforced in the database where required — not only in application code.
- [ ] Sensitive operations are transactional and idempotent; concurrency cases considered.
- [ ] Authorization/ownership checks are present (guest/host/admin); no sensitive data leaked.
- [ ] Validation and error codes follow `docs/api/api-guidelines.md` (if API touched).
- [ ] Database changes: constraints/keys/referential actions reviewed; migration is forward-only; index rationale/plan evidence attached; tests/migrations from empty pass; no history-destroying cascade.
- [ ] Tests added/updated, including negative/edge cases; no tests skipped or weakened to pass.
- [ ] Documentation/decision/open-question records updated where needed.
- [ ] No secrets, real credentials, personal data or generated build artifacts committed.
- [ ] Performance/query-impact considered for queries and list endpoints.
- [ ] Other affected teams have been notified of schema/API/contract changes.
- [ ] All review conversations are resolved and the PR is ready for **Squash Merge**.

<!-- Review comments: prefix blocking / suggestion / nit. Do not merge with unresolved blocking comments. -->
