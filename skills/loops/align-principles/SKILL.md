---
name: align-principles
description: Build and keep a short, ordered set of principles that define what good work looks like in the user's domain (design, analytics, growth, research, QA, product, writing, code review…), so the agent and the user judge by the same standard. Distills every article, guideline, or piece of feedback the user brings into at most ten near-invariant, assertive principles instead of piling up notes. Use when the user wants to set or revisit such standards ("let's define what good X looks like", "what are our principles for X?", "add this article to our principles", "does this guideline change anything?", "rethink this principle", "show me the principles", "좋은 X의 기준을 정리하자", "원칙 같이 정의하자", "이 자료 원칙에 반영해줘", "원칙 재고해보자", "원칙 보여줘").
---

# align-principles

The goal: the user and the agent judge work by the same standard. That standard is a set of principles that decide what a *good result* is in one domain — **at most ten, ordered by importance, each a near-invariant assertive sentence**. Principles are distilled, not accumulated: as inputs grow, the document does not get longer, it gets firmer.

## What a principle is

**A principle is a criterion for whether a result is good that holds when the context changes and that the user has agreed to. When two principles conflict, the one ranked higher (smaller number) wins.**

- **It judges results**, not ways of working.
- **It is decidable**: you can point at a result and say "this violates it".
- **It is invariant**: numbers and tools change, so they are not principles.
- **It is agreed**: it is the user's judgment written down. The agent proposes; the user owns the order, additions, and removals. Say so briefly the first time the skill runs in a conversation, along with where the files live.
- **Order breaks ties**: on conflict, the higher-ranked principle wins. If "make users want to come back" ranks below "side with the user's interest", a guilt-based reminder fails. So ordering is a value question for the user, never a formatting choice.

What is not a principle, and where it goes instead:

- A way of working ("judge by evidence") → the agent's own standing instructions or the user's working notes.
- Numbers and thresholds → review questions in `process.md`.
- Goals or metrics for one project → that project.
- Cases → the principle's example in `process.md`.

## Personal state (zero-trace)

- Root: `${XDG_DATA_HOME:-$HOME/.local/share}/identity16-skills/principles/<topic>/`, where `<topic>` is a short kebab-case slug for the domain (`design`, `analytics`). A user may keep several topics; ask which one only when it is not clear from the conversation.
- If the user names another personal location (for example, their agent's own notes directory), use it instead.
- Never write any of this, or any mention of this skill, inside a target project's repo — files, `.gitignore`, commits, PRs, or issues.

Three files, created on first use:

- `PRINCIPLES.md` — agreed principles only. Each one: a numbered one-line assertive title, then 2–4 assertive sentences, **in the words the user uses** — no jargon or terms of art (those go to review questions). **No** status tags, evidence, sources, numbers, examples, review questions, or history.
- `process.md` — the distillation criteria below, the document rules, and per principle: **one example** (a short concrete case, hypothetical if needed, where this principle judges differently than you would without it — if you cannot write one, the principle is not decidable yet) and review questions (including concrete numbers and thresholds, used when reviewing work). Also a revision history: version, one line on what changed, what the user agreed to.
- `inputs.md` — one entry per input, newest first: what was read (and what was not), then each claim → handling (strengthen / sharpen / absorb / promote / new / drop / hold) and the reason.

## Distillation criteria — a sentence must pass all four

1. **Invariance.** Is it still true when platforms, trends, tools, or the product's stage change? If not, move the changing part (sizes, durations, ratios, counts) to review questions.
2. **Recurrence.** Does it come from at least two independent inputs? With only one, hold it.
3. **Decidability.** Can you write its example? If not, narrow it until you can (e.g. "make it delightful" → "mark the moments of first use, success, and failure").
4. **Non-redundancy.** Is it a special case of an existing principle? Then absorb it into that principle as a sentence or a review question.

## Each time an input arrives (article, link, guideline, talk, feedback)

Tell the user what you are reading and what you will do with it, then:

1. **Read all of it.** When the user asks for "all", do not sample; split large sets and read the parts in parallel if you can. List anything you could not read, with the reason (redirect, video only, behind a login, skipped as off-topic from its title).
2. **Extract only "why this is good" claims.** Drop examples, feature descriptions, and taste. Attach a short quote to each claim.
3. **Challenge the existing principles; do not append.** Handle each claim in exactly one way:
   - **Strengthen** — evidence accumulates; the sentence stays.
   - **Sharpen** — make an existing sentence more precise (e.g. "the best input, choice, or error is the one that never has to happen").
   - **Absorb** — becomes a sentence or review question under another principle.
   - **Promote** — lifts a principle's essence one level (e.g. "don't hide costs" → "side with the user's interest").
   - **New** — only if it passes all four criteria and nothing absorbs it. If that would exceed ten, propose which ones to merge.
   - **Drop / hold** — record why (weak reproducibility, context-dependent, not decidable, single source).
4. **Look for conflicts.** Where an input collides with a principle or another input, the collision marks where a principle's boundary goes. Write that line into the sentence, or settle it by order.
5. **Record.** Handling in `inputs.md`; revision history, examples, and changed review questions in `process.md`.

Stay on principles. Project-specific tasks or fixes that come up during a session (a screen to change, a bug spotted in an example) are listed as follow-ups for later, not worked on.

## Decide alone vs. ask the user

**Do it, then report in one line:** sharpening wording on evidence, replacing jargon with the user's words, moving numbers into review questions, adding review questions and examples, moving a sentence to the principle it actually belongs to, recording inputs.

**Ask — these are value judgments:** the order of principles (especially #1), adding or removing a principle, merges that weaken an emphasis, promotions that change a principle's essence, and scope (outcome principle or way of working?). For each:

- The decision, in one line.
- Two options, and what each one loses.
- One recommendation, with the reason.
- A concrete example where the two options judge differently (e.g. "Is a screen showing only a check icon and 'Done' a failure?").

Ask one question at a time, or number them so a short answer maps to exactly one question. If the user answers "go with your recommendation", apply it and record in the history exactly which question and option that agreement covered.

When drafting or reworking several principles, propose **the whole ordered set** for agreement in one go, not one principle at a time — the order is part of what is being agreed.

## Self-check every round

- Did a merge **lose content**? Check that each key sentence of the previous version still lives somewhere.
- Does any principle hold a **sentence off its topic**? Move it to the principle its title matches.
- Did a **way of working, a number, a project goal, or a case** slip into `PRINCIPLES.md`? Move it where the list above says.
- Is every principle **in the user's words**, free of jargon and terms of art?
- Does every principle have an **example** in `process.md`?
- At most ten, and in order of importance?
- Is a principle with **weak evidence** (only secondary sources read, or contested) disclosed as such in the report?

## Report

Conclusion first; in chat, prefer bullets over tables.

1. What changed — the principle number and its new sentence.
2. Evidence — how many sources, with short quotes.
3. What was not read, and where evidence is weak.
4. Value questions, if any, numbered, with a recommendation.
5. Follow-ups noted for later, if any.
6. One next action.

When the user asks to see the principles, show `PRINCIPLES.md` verbatim. If some drafts are not yet agreed, list them under it in a section clearly labelled **Not yet agreed** — never show only the agreed part.

## Put the principles to use

Agreed principles that nothing reads are never used. After the first agreement, offer once to add one line to the agent's own standing instructions or notes (never a target project's repo), for example: "Judge work against the principles in `<path>/PRINCIPLES.md` and cite the principle number." Add it only with the user's yes, and record in the history where it went.

## First run

0. **Scope first.** Confirm in one line what the principles will judge — the role and the decisions it makes (e.g. "screens a product designer ships", "analyses an analyst hands to a team"). Ask if it is unclear.
1. Draft 5–9 principles for that scope from widely cited sources (academic or industry standards). Only include ones you can source. Write them in plain words, each with its example.
2. Format them by the rules above and write `PRINCIPLES.md`, `process.md`, and `inputs.md` (record the sources as the first input).
3. Propose the whole ordered set, and ask only two things, numbered: what belongs in the #1 slot, and which dimension is missing.
4. Once the user agrees, offer the standing-instructions line above.
5. From then on, run the input loop above whenever the user brings something.
