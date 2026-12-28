---
name: principle-codebase
description: Assess a codebase against 30 principles covering code structure, static analysis, automated verification, and documentation. Use when the user asks for a codebase health assessment, wants to know where regressions can slip through, or asks "코드베이스 진단해줘" or "좋은 코드베이스 원칙으로 평가해줘".
references:
  - https://www.youtube.com/watch?v=O_zcc6Xl12g
---

# principle-codebase

This rubric defines, as single-criterion principles, the state of a codebase where people and agents can work without mistakes. It is not tied to any language or repository setup. Its four layers draw on Lauren Tan's Poteto Pyramid.

## Inspired by Poteto Pyramid

The rubric covers the principles built into the codebase, L1–L4 (codebase → static analysis → automated verification → guidance and docs). The pre-merge review that a change (PR) goes through after passing them is covered by the separate [\`principle-code-review\`](../principle-code-review/SKILL.md) skill: an AI review loop repeats until no substantive findings remain, then a rollbackable change with no exception merges directly, and only irreversible, high-risk, or unagreed trade-off changes go through human review before merge.

```text
                 Built into the codebase (L1–L4)

        ┌──────────────────────────────────────────┐
        │          Codebase                         │   ┐
Cost ↑  │   architecture · deep modules · types ·   │   │ deterministic,
  │     │   single implementation                   │   │ no tokens spent
  │     ├──────────────────────────────────────────┤   │
  │     │          Static Analysis                  │   ┘
  │     │   lint · dependency boundaries ·          │
  ▼     │   compiler · CI gates                     │
        ├──────────────────────────────────────────┤
        │          Automated Verification           │
        │   tests · sandbox · migrations · contracts│
        ├──────────────────────────────────────────┤
        │          Guidance and Docs (Prose)        │
        │          AGENTS.md · rules · skills       │
        └────────────────────┬─────────────────────┘
                             │
- - - - - - - - - - - - - - -│- - - - - - - - - - - - - - - -
                             ▼  PR that passed L1–L4

  ┌──── Pre-merge Review (PR Review Gate — principle-code-review) ───────────────────┐
  │                                                                                  │
  │                    ┌─────────────┐                                               │
  │                    │  AI review  │◀────┐                                         │
  │                    └──────┬──────┘     │                                         │
  │                           ├────────────┘ ↺ repeat until 0 substantive findings   │
  │                           │                                                      │
  │                           ▼                                                      │
  │      ┌────────────────────┴────────────────────────┐                             │
  │      │                                             │                             │
  │      │ Rollbackable, no exception                  │ Irreversible, high-risk,    │
  │      │                                             │ or unagreed trade-off       │
  │      │                                             ▼                             │
  │      │                                    ┌────────────────┐                     │
  │      │                                    │  Human review  │                     │
  │      │                                    └────────┬───────┘                     │
  │      ▼                                             │                             │
  │  ┌───────┐                                         │                             │
  │  │ Merge │◀────────────────────────────────────────┘                             │
  │  └───────┘                                                                       │
  │                                                                                  │
  └──────────────────────────────────────────────────────────────────────────────────┘

  Inspired by Poteto Pyramid — Lauren Tan (@poteto)
```

## Rating system

Each principle is measured by one unambiguous criterion and rated at one of three levels. The goal is not a total score; a per-principle label shows directly where the codebase is weak.

| Label | Meaning |
|---|---|
| Good | Meets the bar where agents and people work in the right direction without extra care |
| Needs Improvement | The basic structure is in place, but exceptions or debt remain and should be put on the cleanup priority list |
| Poor | Structural holes let mistakes and regressions repeat; block these first |

## Principle index and routing

Read only the layer files the assessment needs. Load all four only for a full assessment.

| Layer | File | Principles |
|---|---|---|
| L1. Codebase | [l1-codebase.md](./l1-codebase.md) | L1.1 Strict type checking in every module, no type bypass without a reason<br>L1.2 Modules hide internal complexity behind a simple interface<br>L1.3 No unused code unreachable from execution entry points<br>L1.4 Logic and config that change together for the same reason are not copied in two places<br>L1.5 One implementation and tool per role across the repo<br>L1.6 Shared data contracts across boundaries derive from a single source of truth |
| L2. Static Analysis | [l2-static-analysis.md](./l2-static-analysis.md) | L2.1 Formatting and basic code rules enforced by static tools, not human review<br>L2.2 Repeated mistakes and forbidden patterns promoted to static rules, not guidance docs<br>L2.3 Dependency direction and cycles between modules/layers enforced by static rules<br>L2.4 No ignored warnings, no bypassing checks with suppression comments<br>L2.5 Every active module passes the pre-merge static analysis gate, no unverified bypass<br>L2.6 Static checks run locally with one fast command and return actionable errors<br>L2.7 Secret exposure and known dependency vulnerabilities blocked by pre-merge static scans |
| L3. Automated Verification | [l3-verification.md](./l3-verification.md) | L3.1 Verification reproduces in a clean sandbox without personal machine setup<br>L3.2 Verification runs against local stand-ins, not production secrets or external servers<br>L3.3 Every active app/package with runtime logic has automated behavior tests<br>L3.4 Every test suite has an assigned execution stage; critical checks run in pre-merge CI<br>L3.5 Skipped tests (missing environment or flags) fail instead of passing<br>L3.6 No neglected flaky tests<br>L3.7 Behavior bugs not preventable by structure or static rules get a test case when fixed<br>L3.8 Critical user execution paths not caught by unit tests verified by real startup/execution<br>L3.9 DB schema changes verified by applying migrations to an isolated test DB<br>L3.10 Backward compatibility of contracts used by other modules or deployed clients checked before merge |
| L4. Guidance and Docs | [l4-guidance.md](./l4-guidance.md) | L4.1 Defects and tech debt not parked in KNOWN_ISSUES-style docs<br>L4.2 Rules not yet automated but enforceable by types, lint, or tests move up from docs<br>L4.3 Paths, commands, and scripts in guidance docs match the real codebase<br>L4.4 Docs do not restate what code, config, or existing static rules already say<br>L4.5 Always-loaded root guidance keeps only the core; task/area rules move to on-demand skills or path rules<br>L4.6 Guidance and skills that are not read or do not improve quality are deleted<br>L4.7 Judgment criteria that cannot be automated include concrete failure cases, not abstract slogans |

Routing hints:
- Architecture, types, duplication, dead code → L1.
- Lint, CI gates, warnings, security scans → L2.
- Tests, sandboxes, flaky tests, migrations, API compatibility → L3.
- AGENTS.md, rules, skills, stale docs → L4.

## Assessment procedure

1. State the scope. Cover all 30 principles unless the user asks for a narrower assessment.
2. Open only the layer files in scope. Follow each principle's measurement method. Cite the principle ID (e.g. L1.2), the measured value, and the evidence (`file:line`, command output, or a CI run). If evidence is missing, explain what would settle the question and leave the principle unrated.
3. Apply each principle's own thresholds for **Good**, **Needs Improvement**, or **Poor**. Report each rating separately, without a total score. Lead with the most serious gaps, what could go wrong, and the fix suggested by the rubric.

Report in the conversation. Leave the target project unchanged and keep all assessment notes out of its files, commits, PRs, and issues.
