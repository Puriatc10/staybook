# GitHub Actions — CI Foundation (Inactive)

**No active workflow exists in this directory.** GitHub Actions executes only `.yml`/`.yaml` files placed directly in this folder, so the template files use the `.disabled` extension and are ignored.

## Files

| File | Owner | Status | Purpose |
|---|---|---|---|
| `backend-ci.yml.disabled` | Backend team | Inactive template | Placeholder for backend lint/build/unit/integration checks |
| `frontend-ci.yml.disabled` | Frontend team | Inactive template | Placeholder for frontend lint/type-check/test/build checks |
| `database-ci.yml.disabled` | Database team | Inactive template | Placeholder for migrations, seed, DB constraint/transaction/concurrency/privilege checks |

There is **no** integration/E2E workflow yet; it will be added after backend, frontend and a canonical seed can run together. See [ci-strategy.md](../../docs/development/ci-strategy.md) §4.4.

## Rules for activation (later)

1. The owning team's stack decision is accepted and its project exists. Do not activate a template for a project that does not exist.
2. Replace every `TODO` in the template with verified commands; pin the runtime/database version(s); use an ephemeral test database only.
3. Test the same commands locally first; include evidence in the PR.
4. Rename `<area>-ci.yml.disabled` → `<area>-ci.yml` in a reviewed PR; link the issue and update [ci-strategy.md](../../docs/development/ci-strategy.md) status.
5. Project lead enables the workflow's check as a **required status check** only after it has passed on a real PR.
6. Never add real secrets or production credentials; use test-only values or GitHub secrets. Never let workflows write to shared/persistent databases.

## Current state

- Active workflows: **0**
- Repository remote / branch protection: **not configured**
- Required checks: **none**
- Dockerfiles and `docker-compose.yml` at the repository root are comment-only placeholders and must not be used by CI until teams implement them.

See [CI strategy](../../docs/development/ci-strategy.md) and [Git workflow](../../docs/development/git-workflow.md) for the full plan and the manual GitHub settings checklist.
