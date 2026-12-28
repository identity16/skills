# R1. PR Submission

A reviewer should be able to tell why a PR exists, follow the change to the end, and know what a revert would leave behind.

### Principle R1.1. Single purpose and reviewable diff size

- **If not followed:** Unrelated edits hide behavior changes, and a reviewer who stops halfway can miss a change to a shared caller.
- **How to measure:** Count review units. Group hunks by independently shippable purpose, separating unrelated refactoring and formatting. For each group count one unit per 400 lines added or deleted, rounding up. Exclude reproducible generated output. Keep tests with the behavior they verify.
- **Fix:** Keep each PR focused on one clear purpose. Split unrelated work into separate PRs. For a large change, land independently testable steps.

| Rating | Criterion |
|---|---|
| Good | 1 unit (e.g. a 240-line validation change with its tests) |
| Needs Improvement | 2 units (e.g. 401–800 lines for one purpose, or a small fix mixed with unrelated formatting) |
| Poor | 3 or more units (e.g. a fix, a separate refactor, and a formatting pass) |

### Principle R1.2. Explain why, what changed, and how it was verified in the PR body

- **If not followed:** Reviewers have to reconstruct the request and guess which paths were exercised.
- **How to measure:** Before reading code, count how many questions the body answers directly in a sentence or bullet each. What problem prompted the change? What behavior or implementation changed? Which check ran and what result did it produce? A bare link or “tested” answers none on its own.
- **Fix:** Give the problem, the change, and an observed result. Link longer logs separately.

| Rating | Criterion |
|---|---|
| Good | 3 answers (e.g. retries charged twice, retries now reuse the payment key, replay test recorded one charge) |
| Needs Improvement | 2 answers (e.g. the fix and test result without the original problem) |
| Poor | 0–1 answers (e.g. only a ticket link and “update validation”) |

### Principle R1.3. Keep the PR description aligned with the final diff

- **If not followed:** A reviewer may approve a promise that later commits removed or miss a new side effect.
- **How to measure:** Compare the body at merge time with the final base-to-head diff, including review fixes. For an open PR use the current pair. Count distinct changes in behavior, scope, or verification that the body omits or describes incorrectly. Count a replaced behavior once.
- **Fix:** Update the body after review fixes and remove claims that no longer hold.

| Rating | Criterion |
|---|---|
| Good | 0 mismatches (e.g. both body and diff reflect the revised retry limit) |
| Needs Improvement | 1 mismatch (e.g. the body still promises three attempts after a reduction to two) |
| Poor | 2 or more mismatches (e.g. a stale retry limit and an undocumented cache write) |

### Principle R1.4. Organize commits into meaningful, revertible units under any merge strategy

- **If not followed:** Even with Squash Merge, the PR commit log remains visible. Scattered fixes obscure the sequence and make individual changes hard to undo.
- **How to measure:** Inspect the PR commits before squashing. Count each commit once if its message fails to identify the change, it mixes independent purposes, or it needs a later repair to form a working unit. Check the patch against its parent and whether reverting the unit in reverse dependency order leaves a coherent state.
- **Fix:** Fold repairs into the commit they complete, separate unrelated changes, and name the reason for each unit.

| Rating | Criterion |
|---|---|
| Good | 0 deficient commits (e.g. `Reject expired invites` includes the regression test) |
| Needs Improvement | 1 deficient commit (e.g. a standalone `fix` that repairs the preceding commit) |
| Poor | 2 or more deficient commits (e.g. `wip` followed by `fix`) |

### Principle R1.5. State whether a revert suffices and identify irreversible changes

- **If not followed:** Reverting code can leave deleted rows, backfilled values, or external state in place.
- **How to measure:** Count correct disclosures in the body against the diff. Does a simple `revert` restore the previous behavior and state? Which effects survive it, explicitly saying none when applicable? Credit the second answer only if it covers all such effects.
- **Fix:** State the rollback path and list surviving effects, including destructive migrations, backfills, and external writes.

| Rating | Criterion |
|---|---|
| Good | 2 disclosures (e.g. a revert restores the old reader but cannot recover the dropped column) |
| Needs Improvement | 1 disclosure (e.g. the body says a revert is insufficient without identifying the backfill) |
| Poor | 0 disclosures (e.g. no rollback information, or a claim that reverting cancels sent notifications) |
