# L1. Codebase

The top-priority layer: it shapes code structure, types, boundaries, and single implementations so that the easiest path is the correct one.

### Principle 1. Apply strict type checking to every module, and leave no type bypass without a reason

- **If not followed:** Null or invalid-value errors surface only at runtime, and agents guess implementations without type hints, creating cascading bugs.
- **How to measure:** Share of modules with strict type checking (%) + count of type bypasses without a reason or isolation (disabling types, suppressing checks, unchecked forced casts), excluding generated code.
- **Fix:** Apply the language's strict type options to all modules, and validate external input and environment variables at the entry boundary so only type-safe values pass inward.

| Rating | Criterion |
|---|---|
| Good | 100% strict-checking coverage, 0 type bypasses without a reason |
| Needs Improvement | 50–99% coverage (e.g. only some packages or submodules turn strict options off), or 1–5 type bypasses without a reason (e.g. a few left at legacy boundaries or in tests) |
| Poor | Coverage below 50%, or 6 or more type bypasses without a reason |

### Principle 2. Modules hide internal complexity behind a simple interface

- **If not followed:** Even small changes require editing several files at once, and internal state or implementation details leak out, spreading regression bugs across callers.
- **How to measure:** Count of layer/domain boundary violations + count of shallow modules that pass the deletion test.
- **Fix:** Merge wrappers and helpers that only pass values without real responsibility into the caller or a single module, and hide internal state and lifecycle inside the module boundary.

| Rating | Criterion |
|---|---|
| Good | 0 boundary violations, 0–2 shallow modules |
| Needs Improvement | 0 boundary violations, 3–5 shallow modules (e.g. one state split across two stores so callers must keep them in sync, or several stacked wrapper layers that only pass values through) |
| Poor | 1 or more boundary violations, or 6 or more shallow modules |

### Principle 3. Do not leave unused code that no execution entry point can reach

- **If not followed:** People and agents mistake dead paths for live code, edit the wrong files, or copy outdated implementations.
- **How to measure:** Count of files and symbols not referenced from any execution path, excluding public APIs, routes, CLIs, framework entry points, and dynamic-loading targets.
- **Fix:** Find unused candidates with static analysis, confirm they are not dynamic entry points, and delete them immediately. If history is needed, keep it in git history, not in code.

| Rating | Criterion |
|---|---|
| Good | 0 |
| Needs Improvement | 1–3 (e.g. a few old screens or handlers no longer used, or utility functions whose callers are gone) |
| Poor | 4 or more, or no means to detect unused code at all |

### Principle 4. Do not copy logic or configuration that must change together for the same reason into two places

- **If not followed:** One copy gets updated and the other is missed, so the same rule behaves differently and the same bug is fixed several times.
- **How to measure:** Count of modules or blocks that share the same domain rule or infrastructure config but are copied and maintained in different places (excluding code that only looks similar by chance and changes independently).
- **Fix:** Extract only duplicated logic and config that change for the same reason into one shared module; do not force together code that changes for different reasons.

| Rating | Criterion |
|---|---|
| Good | 0 |
| Needs Improvement | 1–2 (e.g. the same permission or price calculation rule, or identical auth or client initialization config, copied in two places) |
| Poor | 3 or more |

### Principle 5. Use one implementation and one tool per role across the repository

- **If not followed:** Old and new patterns coexist, agents follow the old way, and unfinished migrations harden into permanent debt.
- **How to measure:** Count of coexisting interchangeable patterns or libraries for the same role, plus unfinished migrations (excluding tools used together for different roles).
- **Fix:** Choose one standard implementation per role, migrate the remaining old patterns, and block new use of the old way.

| Rating | Criterion |
|---|---|
| Good | 0 |
| Needs Improvement | 1–2 (e.g. old and new HTTP clients coexisting, or two logger or validation libraries mixed for the same purpose) |
| Poor | 3 or more |

### Principle 6. Derive data contracts shared across boundaries from a single source of truth

- **If not followed:** When either the producer or the consumer changes, the other side's schema or types silently drift, leading to runtime failures.
- **How to measure:** Count of shared contracts (API, DB, event, config schemas) kept in sync by hand across process, storage, or package boundaries (excluding types used only inside a single module).
- **Fix:** Keep the shared schema or interface definition in one place, and derive both sides' types automatically through code generation or a shared contract package.

| Rating | Criterion |
|---|---|
| Good | 0 |
| Needs Improvement | 1–2 (e.g. core APIs are generated from the schema, but some event, config, or endpoint types are still copied by hand) |
| Poor | 3 or more, or mostly defined by hand |

## Reference: Deep vs. shallow module criteria

**Deep module:** A module whose exposed interface (functions, types, state) is small and simple, while it fully hides complex state transitions or domain rules inside.

A shallow module counted in Principle 2 matches at least one of the three signals below, and counts as 1 only when merging or removing it actually reduces the interface callers must know and the file hopping (passes the deletion test).

- **Excessive dispersion:** Several pass-through layers that only forward values without real transformation are stacked, so understanding one concept means hopping between files (e.g. simple state lookup or forwarding split needlessly into wrapper, adapter, service, and helper).
- **Boundary leak:** A module's internal state or lifecycle leaks outside (global variables, callers, a separate store) (e.g. one domain state split across two stores, so callers must sync both).
- **Split for tests:** Split only to make unit testing easy, not for reuse, so the original code's locality breaks and bugs remain in callers.
