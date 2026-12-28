# L2. Static Analysis

The safety-net layer that blocks repeated mistakes and structural violations deterministically, without spending tokens or human attention.

### Principle 1. Enforce formatting and basic code rules automatically with static tools, not human review

- **If not followed:** Style and simple mistakes consume code review time, and code format drifts with every agent edit, piling up unnecessary diffs.
- **How to measure:** Share of active modules not covered by a formatter or basic linter (%) + count of style rules maintained only through docs or review instead of tools.
- **Fix:** Keep one formatter and basic linter configuration for the whole repo, and check and auto-fix at save, commit, and CI.

| Rating | Criterion |
|---|---|
| Good | 0% uncovered modules, 0 style rules kept only in docs or review |
| Needs Improvement | 1–20% uncovered modules (e.g. only some scripts or auxiliary packages excluded), or 1–2 manual style rules |
| Poor | More than 20% uncovered modules, or no formatter or linter at all |

### Principle 2. Promote repeated mistakes and forbidden patterns to static rules instead of guidance docs

- **If not followed:** If the same mistake is written only in prompts or docs, agents break it again as context grows, and token and review costs repeat every time.
- **How to measure:** Count of forbidden patterns that appeared 2 or more times in PR reviews, bugs, or guidance but are not blocked by a custom lint or structural rule.
- **Fix:** When the same mistake recurs, add a custom lint rule or AST pattern check before adding docs, so it is blocked deterministically.

| Rating | Criterion |
|---|---|
| Good | 0 repeated mistakes not promoted |
| Needs Improvement | 1–2 (e.g. use of a forbidden API or a missing error handling step repeats in review but remains only as doc guidance) |
| Poor | 3 or more, or no means or practice for adding custom static rules at all |

### Principle 3. Enforce dependency direction and cycles between modules and layers with static rules

- **If not followed:** If boundary rules live only in people's memory, agents create reverse references or cyclic dependencies along the convenient path, and the architecture erodes quickly.
- **How to measure:** Number of key layer/domain boundaries not checked by static tools + count of detected forbidden references and cycles.
- **Fix:** Declare module boundary rules and cycle bans in the linter or build tool, and fail the build on violation.

| Rating | Criterion |
|---|---|
| Good | 100% of key boundaries statically enforced, 0 violations or cycles |
| Needs Improvement | Only some boundaries statically enforced, or 1–3 existing cycle or boundary-violation exceptions remain |
| Poor | No static check for boundaries or cycles, or 4 or more violations left unaddressed |

### Principle 4. Do not leave static-check warnings unaddressed, and block bypassing rules with suppression comments

- **If not followed:** As warnings pile up, people and agents both ignore the output, and agents pass checks with excuse comments and suppressions (disable, ignore, nolint) instead of fixing the root cause, hiding bugs.
- **How to measure:** Count of unresolved warnings printed by builds or lint + count of suppression comments without approval or expiry conditions.
- **Fix:** Promote warnings to errors (fail-on-warning) and keep them at 0; block new suppression comments in CI, or fail unless they have explicit review or an issue link.

| Rating | Criterion |
|---|---|
| Good | 0 unresolved warnings, 0 unapproved suppression comments |
| Needs Improvement | 1–5 warnings, or 1–5 suppression comments left in legacy code (new additions are blocked) |
| Poor | 6 or more warnings left, or agents can freely turn rules off with comments |

### Principle 5. Every active module must pass the pre-merge static analysis gate, with no unverified bypass allowed

- **If not followed:** If modules are left out of checks or the gate can be skipped, broken code enters the main branch and contaminates all later work.
- **How to measure:** Number of active modules missing from the CI static analysis gate + count of bypass paths that pass the gate without real verification.
- **Fix:** Include every active package in one required CI check, and remove bypass paths such as local verification markers or conditional skips.

| Rating | Criterion |
|---|---|
| Good | 0 missing modules, 0 unverified bypass paths |
| Needs Improvement | 1 missing module (e.g. a new package not added to the CI list), or 1 limited exception skip |
| Poor | 2 or more missing modules, no required CI check, or the gate can be skipped via PR body or flags |

### Principle 6. Static checks run locally with one fast command and return errors that can be fixed right away

- **If not followed:** If checks are slow or CI-only, agents cannot fix issues themselves before pushing, and vague error messages cause loops of wrong fixes.
- **How to measure:** Whether one local command exists + static check completion time for changed files (seconds) + whether error messages include file, location, and a fix hint.
- **Fix:** Provide one verification command at the repo root, finish within tens of seconds using incremental or cached runs, and give each rule a message that shows how to fix it.

| Rating | Criterion |
|---|---|
| Good | One command, changed-file checks within 30 seconds, errors with clear location and cause |
| Needs Improvement | Checks split across 2–3 commands, or changed-file checks take 30 seconds to 2 minutes |
| Poor | Cannot run locally (CI only), over 2 minutes, or error output whose cause is hard to tell |

### Principle 7. Block secret exposure and known dependency vulnerabilities automatically with pre-merge static scans

- **If not followed:** When agents handle config files or packages, keys or tokens can be committed or vulnerable dependencies introduced, and human review alone easily misses them.
- **How to measure:** Whether secret scanning and dependency vulnerability static checks are applied + count of unresolved Critical/High security alerts.
- **Fix:** Connect a secret detector and a dependency vulnerability scanner as required gates at commit and PR time, blocking leaks and high-risk packages automatically.

| Rating | Criterion |
|---|---|
| Good | Both secret and dependency scans are required gates, 0 unresolved Critical/High |
| Needs Improvement | Only one of the two is applied, or they only report without blocking merge |
| Poor | Neither secret nor dependency static scan applied, or Critical/High alerts left unaddressed |
