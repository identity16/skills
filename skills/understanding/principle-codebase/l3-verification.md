# L3. Automated Verification

The verification-loop layer where agents and people can prove the result of a change by actually running it. All tooling and verification must be reproducible in a clean cloud sandbox, and execution stages are clearly separated with CI cost in mind.

### Principle 1. The verification environment reproduces in one step in a clean sandbox, without personal computer setup

- **If not followed:** If verification depends on a developer's personal machine SSH setup, global tools, or manually managed DB, cloud agents and fresh CI environments cannot run it, and results differ by environment.
- **How to measure:** In a freshly created isolated environment (cloud sandbox or container), count of steps that require manual installation, personal machine setup, or connecting to a specific host before the full tooling and verification can run after cloning the repo.
- **Fix:** Pin toolchain versions in the repo, and have containers or scripts start and clean up test databases and supporting services automatically.

| Rating | Criterion |
|---|---|
| Good | 0 steps depending on manual setup or a personal machine |
| Needs Improvement | 1–2 (e.g. basic unit tests run in the sandbox, but some integration or device checks are tied to specific local tools or hosts) |
| Poor | 3 or more, or core tests themselves cannot run in a clean sandbox |

### Principle 2. Verification runs against local stand-ins, without connecting to real production secrets or external servers

- **If not followed:** If tests depend on production or alpha API keys or deployed external servers, they cannot run in a sandbox, external outages or data contamination break verification, and security risk grows.
- **How to measure:** Count of test or verification steps that need production/alpha credentials, real external accounts, or deployed external hosts to run.
- **Fix:** Isolate external auth, payment, and storage integrations with local stand-ins (mocks, stubs, emulators) and test-only dummy secrets and fixtures, so they run the same offline and in sandboxes.

| Rating | Criterion |
|---|---|
| Good | 0 checks depending on production secrets or real external servers |
| Needs Improvement | 1–2 (e.g. core unit and integration tests are isolated, but some smoke or E2E checks require a deployed alpha environment or external account) |
| Poor | 3 or more, or basic test or development environment example files tied to real production or alpha credentials |

### Principle 3. Every active app or package with runtime logic has automated tests that verify its behavior

- **If not followed:** Modules that only pass type checks and builds merge without any signal when actual behavior breaks, and agents cannot prove the result of their changes.
- **How to measure:** Number of active apps/packages containing runtime logic that have 0 behavior test files (excluding packages that only hold type definitions or static assets).
- **Fix:** For each active module without tests, first add an automated test suite that verifies at least its key entry points and main branches.

| Rating | Criterion |
|---|---|
| Good | 0 active apps/packages with 0 tests |
| Needs Improvement | 1–2 (e.g. backend and core libraries have tests, but a few apps such as the admin web or auxiliary clients have none) |
| Poor | 3 or more, or 50% or more of all active apps/packages lack behavior tests |

### Principle 4. Every test suite has an assigned execution stage (pre-merge CI, local/sandbox, scheduled run), and critical checks are wired into pre-merge CI

- **If not followed:** Putting every test into per-PR CI makes cost and wait time explode; conversely, test suites with no execution path stay broken without anyone noticing.
- **How to measure:** Number of orphan test suites not connected to any execution path + number of critical core regression checks missing from pre-merge CI.
- **Fix:** Explicitly place test suites by cost and importance: pre-merge CI (core regressions), local/sandbox (full and UI verification), scheduled runs (heavy E2E); fail a check when an unconnected suite appears.

| Rating | Criterion |
|---|---|
| Good | 0 orphan test suites, 100% of critical checks wired into pre-merge CI |
| Needs Improvement | 1 orphan suite, or some core checks remain local or manual only |
| Poor | 2 or more orphan suites, or no pre-merge CI that runs critical checks at all |

### Principle 5. Tests skipped because of a missing environment or a flag fail instead of being treated as passing

- **If not followed:** If verification is skipped because a tool is not installed, an environment variable is missing, or a test is marked skip or pending, yet the result is green, broken code passes as if verified.
- **How to measure:** Count of tests or scenarios that were skipped due to unmet conditions, flags, or exit-code exceptions while the overall run still ended successfully (exit 0).
- **Fix:** In CI and required verification modes, fail if even one test is skipped, and return an error immediately instead of silently skipping when a required tool or environment variable is missing.

| Rating | Criterion |
|---|---|
| Good | 0 tests or scenarios skipped and treated as passing |
| Needs Improvement | 1–2 (e.g. core unit tests block skips, but some browser or auxiliary smoke checks pass when the tool is missing or the scenario is pending) |
| Poor | 3 or more, or the whole verification command ends successfully even when the environment is not ready |

### Principle 6. Do not leave flaky tests, which alternate between pass and fail on the same code, unaddressed

- **If not followed:** Once tests start failing by chance, people and agents dismiss even real failures with retries, and trust in automated verification as a whole collapses.
- **How to measure:** Count of tests that both passed and failed on the same commit in the last 30 days + count of tests recorded as flaky in docs or issues but still unresolved.
- **Fix:** Make time, randomness, port conflicts, and DB readiness waits deterministic; if the cause cannot be fixed right away, quarantine the test and fix it first instead of hiding it with retries or doc notes.

| Rating | Criterion |
|---|---|
| Good | 0 unresolved flaky tests |
| Needs Improvement | 1–2 (e.g. a few integration or browser tests whose cause is known and has an open fix issue) |
| Poor | 3 or more left, or a habit of merging by retrying whenever a test fails |

### Principle 7. When fixing a behavior bug that structure or static rules cannot prevent, add that scenario as a test case

- **If not followed:** If a runtime bug that types or lint cannot block is fixed in code only, the same defect quietly returns during later refactors or agent edits.
- **How to measure:** Share (%) of recent bug-fix PRs where the bug was not prevented by L1 (structure/types) or L2 (static rules), yet no test case for that behavior scenario was added.
- **Fix:** When fixing a bug, first check whether L1 or L2 can prevent it structurally; if the bug can only be checked through runtime behavior, include a test case for that condition in the same PR.

| Rating | Criterion |
|---|---|
| Good | 0% of in-scope bug-fix PRs missing the test |
| Needs Improvement | 1–20% missing (e.g. a few cases where the test was added in a follow-up PR right after an urgent hotfix) |
| Poor | More than 20% missing, or no standard for adding tests when fixing bugs |

### Principle 8. Critical user execution paths not caught by unit tests are verified automatically by actually starting and running them

- **If not followed:** Even when function-level tests pass, failures occur in app startup, routing, screen interaction, or CLI argument handling, and relying only on manual screenshots slows verification and hurts reproducibility.
- **How to measure:** Number of critical execution paths — service startup and health checks, key user screen flows, main CLI commands — without automated execution checks (smoke or E2E).
- **Fix:** Put 1–2 critical startup or round-trip paths into pre-merge CI as light automated smoke checks, and run broader UI and scenario checks automatically in local/sandbox or scheduled runs.

| Rating | Criterion |
|---|---|
| Good | 0 unverified critical execution paths |
| Needs Improvement | 1–2 (e.g. API server startup smoke is automated, but key screen flows rely on manual screenshot checks) |
| Poor | 3 or more unverified, or all critical execution paths rely only on manual human checks |

### Principle 9. DB schema changes are verified automatically by actually applying migrations to an isolated test DB

*(Not applicable to repositories without a DB schema.)*

- **If not followed:** If only mock DBs or code models are checked, foreign-key ordering, upgrade conflicts with existing data, and schema mismatches between services surface only at production deployment.
- **How to measure:** Number of schemas, among services that have DB schemas or migrations, not automatically verified by applying them to an isolated test DB in both empty and previous-schema states (not applicable to repositories without a DB schema).
- **Fix:** Keep a pipeline that automatically verifies upgrades from the previous version, repeated application (idempotency), and agreement between models and the actual schema, in an isolated test DB container.

| Rating | Criterion |
|---|---|
| Good | 0 unverified schemas (or no DB schema) |
| Needs Improvement | Only empty-DB application is verified automatically; upgrades from the previous schema or model consistency across services are not verified |
| Poor | Migrations rely only on manual application, or are tested only against a mock DB |

### Principle 10. Interface contracts used by other modules or deployed clients are checked automatically for backward compatibility before merge

*(Not applicable to repositories without external consumers.)*

- **If not followed:** Breaking a contract of an API, Proto, event, or public package that older apps, kiosks, or external services still call, without realizing it, causes field incidents immediately after deployment.
- **How to measure:** Number of interface contracts that external consumers or deployed clients depend on and that lack an automated backward-compatibility check against the previous version (not applicable to internal-only repositories without external consumers).
- **Fix:** Automatically compare OpenAPI, Proto, event schemas, and public package interfaces against the last deployment or a baseline commit, and block compatibility-breaking changes in pre-merge CI.

| Rating | Criterion |
|---|---|
| Good | 0 external contracts without a backward-compatibility check (or no external consumers) |
| Needs Improvement | Only some core contracts (e.g. the main RPC) are checked, while auxiliary APIs or event schemas rely on manual checks |
| Poor | No automated backward-compatibility check at all for contracts that have external consumers |

## Reference: Verification execution stages (CI vs. local/sandbox vs. scheduled)

To control CI time and cost while eliminating test blind spots, every verification suite is explicitly placed in one of the three stages below.

| Stage | Role | Includes |
|---|---|---|
| Pre-merge CI (required gate) | Quickly and deterministically block core regressions that are costly to recover from, on every PR | Core unit/integration tests (can run selectively for the affected scope), DB migrations, interface backward compatibility, minimal startup and 1–2 core flow smoke checks |
| Local / agent sandbox | Let agents and developers prove results right after a change, and check scenarios too heavy to put on CI every time | Full unit/integration suites, browser UI flows and full E2E, heavy fixture scenarios |
| Scheduled / post-deploy (optional) | Periodically check slow or expensive verification that would otherwise be neglected and rot, instead of running it on every PR | Full E2E suites, multi-OS/device matrices, post-deploy environment smoke checks |
