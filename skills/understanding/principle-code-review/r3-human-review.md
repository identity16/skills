# R3. Human Review

Human review resolves decisions that still need human judgment after AI review. Repeated findings show where the codebase or review criteria can take over.

### Principle R3.1. Reserve human review for irreversible changes, high risk, or unagreed trade-offs

- **If not followed:** Routine PRs wait for redundant approval while decisions with lasting consequences can go unexamined.
- **How to measure:** Compare the actual route after AI review with the diff, rollback evidence, and recorded agreements. Count misrouted PRs. Require human review for any irreversible effect, high-risk change to payments, authorization, or data integrity, or unagreed trade-off. All other rollbackable PRs go directly to merge.
- **Fix:** Record the trigger for human review and route it to the responsible owner. Remove routine approval requests when no trigger applies.

| Rating | Criterion |
|---|---|
| Good | 0 misrouted PRs (e.g. a reversible label fix goes straight to merge and a reversible payment change gets human review) |
| Needs Improvement | 1 unnecessary human review and no missed exceptions (e.g. a copy edit waits for approval) |
| Poor | 2 or more unnecessary reviews or any missed exception (e.g. a destructive migration merges without human review) |

### Principle R3.2. Do not re-verify what static analysis, tests, and AI review already checked

- **If not followed:** Rechecking covered cases leaves less time for product direction, architecture trade-offs, and domain intent.
- **How to measure:** Count human review requests that repeat a conclusion already established by static analysis, tests, or AI review on the same revision. Match the exact behavior and inputs. A new domain constraint or evidence that a check is incomplete is a separate question.
- **Fix:** Link existing results and ask which behavior the product requires or which architectural cost the maintainer accepts.

| Rating | Criterion |
|---|---|
| Good | 0 redundant requests (e.g. asking whether a refund policy should apply to partial returns) |
| Needs Improvement | 1 redundant request (e.g. asking to rerun a passing boundary test on unchanged code) |
| Poor | 2 or more redundant requests (e.g. repeating both a lint check and a verified AI review finding) |

### Principle R3.3. Promote repeated human findings into earlier checks

- **If not followed:** Reviewers have to remember the same rule on every PR, and the next author can make the same mistake.
- **How to measure:** Group human findings by the rule that would prevent them across PRs in the stated period. For rules raised on at least two distinct PRs, count those still missing from code structure (L1), static rules (L2), automated verification (L3), or AI review criteria at the end of the period. Verify each claimed safeguard against a prior example.
- **Fix:** Make the invalid state unrepresentable, add a static rule or regression test, or give AI review a concrete failure case when judgment is required.

| Rating | Criterion |
|---|---|
| Good | 0 unaddressed recurring rules (e.g. a type now prevents mixing currencies) |
| Needs Improvement | 1 unaddressed recurring rule (e.g. reviewers still flag missing tenant filters by hand) |
| Poor | 2 or more unaddressed recurring rules (e.g. both missing tenant filters and duplicate retries recur only in comments) |
