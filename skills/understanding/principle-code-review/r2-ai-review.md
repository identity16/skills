# R2. AI Review

AI review checks the change against its intent and the paths it can actually take. For R2.1–R2.4, compare each reviewed revision with its review comments, later fixes, and confirmed regressions. Count each missed finding once across revisions, even if it was fixed later.

### Principle R2.1. Catch intent mismatches and unintended side effects

- **If not followed:** A local fix can silently broaden permissions, charge twice, mutate shared state, or break other callers.
- **How to measure:** Trace the requested behavior from the issue and PR through changed branches and their callers. Count confirmed deviations or unintended effects that AI review failed to flag while present.
- **Fix:** Compare expected and actual results for each affected caller, including permission checks and shared writes.

| Rating | Criterion |
|---|---|
| Good | 0 misses (e.g. AI review caught a filter that exposed private records) |
| Needs Improvement | 1 miss (e.g. a shared cache now returns another user's preferences) |
| Poor | 2 or more misses (e.g. an extra charge and a broken caller) |

### Principle R2.2. Catch actually reachable edge cases

- **If not followed:** The normal path works while retries, concurrent calls, or boundary inputs corrupt state.
- **How to measure:** Trace failure paths, possible interleavings, and boundary values from real entry points. Count defects missed by AI review for which a test or execution trace shows a permitted input or schedule and a wrong result.
- **Fix:** Give the shortest reachable sequence, the expected result, and the observed failure.

| Rating | Criterion |
|---|---|
| Good | 0 misses (e.g. AI review caught concurrent requests claiming the last slot) |
| Needs Improvement | 1 miss (e.g. a timeout after a successful write causes a duplicate on retry) |
| Poor | 2 or more misses (e.g. a lost concurrent update and rejection of the allowed maximum) |

### Principle R2.3. Flag out-of-scope and irreversible changes

- **If not followed:** An unrelated edit can land unnoticed, or a rollback can leave permanent data changes.
- **How to measure:** Compare each change with the request and trace what survives a simple `revert`. Count changes for which AI review missed an applicable scope or rollback warning, once per change. Compare the PR body with the final diff and inspect the commit log before squashing. Add one miss for each body mismatch or junk commit (e.g. `wip` or `fix`) that AI review failed to flag. Also count a miss when a verification claim such as “CI passed” or “E2E passed” does not match the workflow or test that actually ran: a mock instead of the changed runtime, another browser or OS, a static check only, or a core runtime upgrade with no check of the coupled SDK’s official compatibility range. Flag only a mismatch shown by that workflow, test, or dependency record, not a guess. R1.3 and R1.4 rate the submission itself.
- **Fix:** Point to the unrelated hunk or surviving effect and request separation or an explicit recovery plan. Cite stale claims and junk commits so the author can update the body and clean up the log.

| Rating | Criterion |
|---|---|
| Good | 0 misses (e.g. AI review identified a destructive migration before merge) |
| Needs Improvement | 1 miss (e.g. an unrelated change to default permissions, or “E2E passed” while only a mocked browser ran) |
| Poor | 2 or more misses (e.g. a stale rollback claim and a `wip` commit that AI review overlooked) |

### Principle R2.4. Catch trade-offs that lack agreement from the responsible owner

- **If not followed:** A technically valid shortcut can reverse a product or maintenance decision.
- **How to measure:** Compare the diff with documented product owner or maintainer direction. Count conflicting decisions AI review left unchallenged. Exclude a decision if the PR, issue, or comments record agreement from the responsible person on that specific trade-off. Silence alone is insufficient.
- **Fix:** Cite the prior decision and identify whose agreement would settle the exception.

| Rating | Criterion |
|---|---|
| Good | 0 misses (e.g. the product owner explicitly accepted slower updates for lower cost) |
| Needs Improvement | 1 miss (e.g. a cache adds stale results against a freshness requirement without agreement) |
| Poor | 2 or more misses (e.g. both a freshness compromise and a dependency the maintainer ruled out) |

### Principle R2.5. Exclude noise comments

- **If not followed:** Authors spend review cycles disproving impossible failures and sorting preferences from defects.
- **How to measure:** Count distinct posted findings that misread the code, express only taste or a `consider` suggestion, assume an unreachable path, or report an unrelated pre-existing problem. Check the base revision, input constraints, and external guarantees. Exempt high-impact existing defects such as a confirmed authorization bypass.
- **Fix:** Trace each claim before posting. Drop a zero-ID warning when the only source is a DB sequence starting at 1, or a payment case the provider rejects before delivery. Recheck if imports or retries bypass that guard.

| Rating | Criterion |
|---|---|
| Good | 0 noisy findings (e.g. a confirmed pre-existing security issue is the only exception raised) |
| Needs Improvement | 1 noisy finding (e.g. treating a read-only display as an interactive control) |
| Poor | 2 or more noisy findings (e.g. an unrelated old display bug and a naming preference) |

### Principle R2.6. Repeat AI review until zero substantive findings remain without duplicate or non-review comments

- **If not followed:** An unresolved defect can slip through, and repeated conclusions or status messages hide new evidence.
- **How to measure:** Count review failures. Count each substantive finding still open at handoff, each repeated conclusion without a relevant diff change, and each non-review post. Count a missing final zero-finding check once if the loop ended without one. A finding closes only with a verified fix or a reasoned rejection.
- **Fix:** Recheck changed paths after fixes and record reasons for rejections. Confirm zero remaining findings on the final revision in the review record. Keep usage-limit notices and progress logs out of PR comments.

| Rating | Criterion |
|---|---|
| Good | 0 failures (e.g. a fix was verified and a second claim rejected with a trace) |
| Needs Improvement | 1 duplicate or non-review post with a confirmed clean finish (e.g. one progress log) |
| Poor | 2 or more failures, or any unresolved finding or missing final check (e.g. review stopped after a fix without checking it) |
