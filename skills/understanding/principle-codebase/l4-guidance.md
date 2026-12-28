# L4. Guidance and Docs

The layer that keeps, at a minimum, only the domain and product judgment criteria that L1–L3 cannot enforce. It removes duplicated or automatable prose and neglected defect docs, and keeps only guidance whose effect is verified.

### Principle 1. Do not record defects and technical debt in documents like KNOWN_ISSUES and leave them there

- **If not followed:** If bugs, flaky tests, and structural defects that should be fixed are only piled up as known issues in codebase docs or comments, the motivation to fix them disappears, and people and agents treat the defects as normal.
- **How to measure:** Count of defect documents (KNOWN_ISSUES.md, etc.) that only record unresolved bugs, flaky tests, or temporary workarounds and have been left for 30 days or more, or count of neglected items without an expiry or issue link.
- **Fix:** Fix defects at the root in L1–L3; move items that cannot be fixed now to an issue tracker with an owner and priority instead of stacking them in repo docs, and remove the defect document.

| Rating | Criterion |
|---|---|
| Good | 0 neglected defect documents, 0 untracked neglected items |
| Needs Improvement | A defect document remains, but every item has an issue link and a resolution deadline, and only 1–3 items await cleanup |
| Poor | Defects and debt accumulate in docs without issue tracking, or 4 or more items remain unresolved for 30 days or more |

### Principle 2. Rules that are not yet automated but can be enforced by types, lint, or tests do not stay in docs; promote them to a higher layer

- **If not followed:** If rules a machine can check are written only in docs, agents break them more easily as context grows, and token and review costs repeat on every task.
- **How to measure:** Count of mechanically enforceable rules written in guidance, rules, or skill docs for which no L1–L3 automated check has been implemented yet.
- **Fix:** Implement the rule anew with types, lint, or tests, confirm it catches real violations, then delete the old doc text completely. However, do not delete operational or security guardrails until the enforcing code actually works and is verified.

| Rating | Criterion |
|---|---|
| Good | 0 enforceable rules not yet promoted |
| Needs Improvement | 1–2 (e.g. forbidden patterns or required pre-run checks still remain only in doc checklists) |
| Poor | 3 or more, or running tests or lint is maintained only by doc instructions instead of CI |

### Principle 3. File paths, commands, and scripts written in guidance docs match the actual codebase

- **If not followed:** If docs point to deleted files or changed commands, agents wander looking for paths that do not exist or run the wrong verification steps, wasting time.
- **How to measure:** Count of file paths, run commands, scripts, and environment variables in AGENTS.md, README, rules, or skill docs that do not match the actual repo or do not work.
- **Fix:** When moving code or changing scripts, update the docs that reference them, and where possible check the validity of paths and commands in docs automatically.

| Rating | Criterion |
|---|---|
| Good | 0 mismatched or broken references |
| Needs Improvement | 1–2 (e.g. a few old paths or commands remain in auxiliary guides or old skills) |
| Poor | 3 or more, or key paths or commands in root guidance (AGENTS.md, etc.) differ from the actual repo |

### Principle 4. Do not restate in docs what code, config files, or existing static rules already contain

- **If not followed:** Repeating package scripts, directory structure, type definitions, or existing lint rules in docs bloats context, and the docs become false as soon as the code changes.
- **How to measure:** Count of duplicated paragraphs or rules that merely restate what code, config files, existing linters, and compilers already contain or enforce.
- **Fix:** Delete immediately, without new tooling work, explanations that are obvious from reading the code or config, and duplicated prose left next to rules that are already automated.

| Rating | Criterion |
|---|---|
| Good | 0 mere restatements or duplicated prose |
| Needs Improvement | 1–3 (e.g. some script descriptions, or summaries of rules already in lint, remain in docs) |
| Poor | 4 or more, or much of the docs is a duplicate copy of code structure, config files, or lint rules |

### Principle 5. Keep always-loaded root guidance to the minimum core, and separate task-specific or area-specific rules into on-demand skills or path-specific rules

- **If not followed:** If root guidance loaded in every session (AGENTS.md, CLAUDE.md) also carries specific task procedures or sub-app rules, context efficiency drops and important principles get buried.
- **How to measure:** Size of the always-loaded root guidance files (bytes, lines) + count of task-specific or directory-specific rules mixed into the root that are not common to the whole repo.
- **Fix:** Keep only concise core principles that always apply repo-wide in root guidance; move specific workflows to on-demand skills and specific package rules to rules at that path.

| Rating | Criterion |
|---|---|
| Good | Root guidance contains only concise repo-wide core, 0 task-specific or path-specific rules mixed in |
| Needs Improvement | Detailed rules for 1–2 areas are mixed into root files but can be separated |
| Poor | Procedures for all apps, tasks, and deployments are piled into one root guidance file and bloated |

### Principle 6. Delete guidance and skills that are not actually read or do not improve work quality

- **If not followed:** As outdated guidance and skills pile up that agents never open or that even lower result quality, maintenance cost grows and model judgment gets clouded.
- **How to measure:** Number of dead rules/skills never referenced in recent work + count of docs shown to have no improvement or a negative effect when compared with and without them (e.g. ablation).
- **Fix:** Periodically check actual use and effect of guidance and skills, and decisively delete docs that fall short; when repeated failures appear, move them to L1–L3 checks instead of adding prose.

| Rating | Criterion |
|---|---|
| Good | 0 unused or ineffective guidance/skills |
| Needs Improvement | 1–2 (e.g. skills made for a past migration or one-off task left without cleanup) |
| Poor | 3 or more left, or no process at all to check and clean up the effectiveness of guidance and skills |

### Principle 7. When keeping judgment criteria that cannot be automated in docs, include concrete failure cases instead of abstract slogans

- **If not followed:** Abstract sentences like "write cleanly" or "change carefully" only spend tokens and do not change the agent's actual behavior.
- **How to measure:** Count of judgment criteria kept in docs because they cannot be automated in L1–L3 that are written only as abstract slogans, without concrete failure cases or distinguishing examples.
- **Fix:** For each domain or product judgment criterion worth keeping in docs, include at least one real failure case showing which wrong choice happens in which situation, so the behavior standard is clear.

| Rating | Criterion |
|---|---|
| Good | 0 abstract slogans without failure cases |
| Needs Improvement | 1–2 (e.g. key judgment criteria have examples, but some general statements remain) |
| Poor | 3 or more, or most guidance consists of generic slogans without concrete examples |
