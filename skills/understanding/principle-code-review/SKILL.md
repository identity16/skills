---
name: principle-code-review
description: Assess a PR or review process against 14 principles covering PR submission, AI review, and human review. Use when the user asks for a code review process assessment, wants to know which changes need human review, or asks "코드리뷰 원칙" or "리뷰 프로세스 진단해줘".
---

# principle-code-review

This rubric defines, as single-criterion principles, the state of a review process where people and agents can tell what a PR changes, what could go wrong, and which decisions still need human judgment. It is not tied to any language or merge strategy.

## Pre-merge Review Gate

After the checks built into the codebase (L1–L4), AI review runs until no substantive findings remain. An exception takes precedence even when the code can be reverted.

```text
                 PR that passed L1–L4
                          │
                          ▼
                   ┌─────────────┐
                   │  AI review  │◀────┐
                   └──────┬──────┘     │
                          ├────────────┘ ↺ repeat until 0 substantive findings
                          │
                          ▼
     ┌────────────────────┴────────────────────────┐
     │                                             │
     │ Rollbackable, no exception                  │ Irreversible, high-risk,
     │                                             │ or unagreed trade-off
     │                                             ▼
     │                                    ┌────────────────┐
     │                                    │  Human review  │
     │                                    └────────┬───────┘
     ▼                                             │
 ┌───────┐                                         │
 │ Merge │◀────────────────────────────────────────┘
 └───────┘
```

## Rating system

Each principle is measured by one unambiguous criterion and rated at one of three levels. A per-principle label shows directly where the review process is weak. There is no total score.

| Label | Meaning |
|---|---|
| Good | Reviewers can follow the PR and resolve the risks the principle covers |
| Needs Improvement | The basic review process is in place, but gaps still cause avoidable work |
| Poor | Gaps let substantive findings or unresolved decisions reach merge and should be addressed first |

## Principle index and routing

Read only the stage files the assessment needs. Load all three only for a full assessment.

| Stage | File | Principles |
|---|---|---|
| R1. PR Submission | [r1-pr-submission.md](./r1-pr-submission.md) | R1.1 Keep the diff small enough to review for one purpose<br>R1.2 Explain why, what changed, and how it was verified in the PR body<br>R1.3 Keep the PR description aligned with the final diff<br>R1.4 Organize commits into meaningful, revertible units under any merge strategy<br>R1.5 State whether a revert suffices and identify irreversible changes |
| R2. AI Review | [r2-ai-review.md](./r2-ai-review.md) | R2.1 Catch intent mismatches and unintended side effects<br>R2.2 Catch reachable edge cases<br>R2.3 Flag out-of-scope and irreversible changes<br>R2.4 Catch trade-offs that lack agreement from the responsible owner<br>R2.5 Exclude noise from review comments<br>R2.6 Repeat AI review until zero substantive findings remain without duplicate or non-review comments |
| R3. Human Review | [r3-human-review.md](./r3-human-review.md) | R3.1 Reserve human review for irreversible changes, high risk, or unagreed trade-offs<br>R3.2 Focus human review on decisions that automated checks have not settled<br>R3.3 Promote repeated human findings into earlier checks |

Routing hints:
- PR scope, body, diff size, commit history, rollback → R1.
- Missed defects, noisy comments, repeated findings, review completion → R2.
- Approval requirements, redundant checks, recurring human findings → R3.

## Assessment procedure

1. State the scope. Identify the PR and revision or the set of PRs and time period. Cover all 14 principles unless the user asks for a narrower assessment.
2. Open only the stage files in scope. Follow each principle's measurement method. Cite the principle ID (e.g. R2.3), the measured value, and the evidence (PR body, diff, commit log, or review comments). If evidence is missing, explain what would settle the question and leave the principle unrated. A single PR cannot establish recurrence across PRs.
3. Apply each principle's own thresholds for **Good**, **Needs Improvement**, or **Poor**. Report each rating separately, without a total score. Lead with the most serious gaps, what could go wrong, and the fix suggested by the rubric.

Report in the conversation. Leave the target project unchanged and keep all assessment notes out of its files, commits, PRs, and issues.
