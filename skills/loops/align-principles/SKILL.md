---
name: align-principles
description: Build and keep a short, ordered set of principles that define what good work looks like in the user's domain (design, analytics, growth, research, QA, product, writing, code review…), so the agent and the user judge by the same standard. Distills every article, guideline, or piece of feedback the user brings into at most ten near-invariant, assertive principles instead of piling up notes. Use when the user wants to set or revisit such standards ("let's define what good X looks like", "what are our principles for X?", "add this article to our principles", "does this guideline change anything?", "rethink this principle", "show me the principles", "좋은 X의 기준을 정리하자", "원칙 같이 정의하자", "이 자료 원칙에 반영해줘", "원칙 재고해보자", "원칙 보여줘").
---

# align-principles

The goal: the user and the agent judge work by the same standard. That standard is a set of principles that decide what a *good result* is in one domain — **at most ten, ordered by importance, each a near-invariant assertive sentence**. Principles are distilled, not accumulated: as inputs grow, the document does not get longer, it gets firmer.

This is the user's judgment written down. The agent proposes; the user decides anything that changes what the principles value. Say so briefly the first time the skill runs in a conversation, so the user knows what is being kept and where.

## Personal state (zero-trace)

- Root: `${XDG_DATA_HOME:-$HOME/.local/share}/identity16-skills/principles/<topic>/`, where `<topic>` is a short kebab-case slug for the domain (`design`, `analytics`). A user may keep several topics; ask which one only when it is not clear from the conversation.
- If the user names another personal location (for example, their agent's own notes directory), use it instead.
- Never write any of this, or any mention of this skill, inside a target project's repo — files, `.gitignore`, commits, PRs, or issues.

Three files, created on first use:

- `PRINCIPLES.md` — agreed principles only. Each one: a numbered one-line assertive title, then 2–4 assertive sentences. **No** status tags, evidence, sources, numbers, review questions, or history.
- `process.md` — the distillation criteria below, the document rules, review questions per principle (including concrete numbers and thresholds, used when reviewing work against the principle), and a revision history (version, one line on what changed, what the user agreed to).
- `inputs.md` — one entry per input, newest first: what was read (and what was not), then each claim → handling (strengthen / sharpen / absorb / promote / new / drop / hold) and the reason.

## Distillation criteria — a sentence must pass all four

1. **Invariance.** Is it still true when platforms, trends, tools, or the product's stage change? Numbers (sizes, durations, ratios, counts) change, so they are not principles: move them to review questions in `process.md`.
2. **Recurrence.** Does it come from at least two independent inputs? With only one, hold it.
3. **Decidability.** Can you point at a result and say "this violates it"? If not, narrow it until you can (e.g. "make it delightful" → "mark the moments of first use, success, and failure").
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
4. **Look for conflicts.** Where an input collides with a principle or another input (e.g. a guilt-based reminder that lifts a metric vs. the user's interest), the collision marks where a principle's boundary goes. Write that line into the sentence.
5. **Record.** Handling in `inputs.md`; revision history and changed review questions in `process.md`.

## Decide alone vs. ask the user

**Do it, then report in one line:** sharpening wording on evidence, moving numbers into review questions, adding review questions, moving a sentence to the principle it actually belongs to, recording inputs.

**Ask — these are value judgments:** the order of principles (especially #1), adding or removing a principle, merges that weaken an emphasis, promotions that change a principle's essence, and scope (is this an outcome principle or a way of working?). Ask in this shape:

- The decision, in one line.
- Two options, and what each one loses.
- One recommendation, with the reason.
- A concrete example where the two options judge differently (e.g. "Is a screen showing only a check icon and 'Done' a failure?").

If the user answers "go with your recommendation", apply it and record in the history exactly what that agreement covered.

## Self-check every round

- Did a merge **lose content**? Check that each key sentence of the previous version still lives somewhere.
- Does any principle hold a **sentence off its topic**? Move it to the principle its title matches.
- Did a **way of working** slip into the outcome principles ("judge by evidence" describes how to work, not what a good result is)? Suggest the user keep it in their own working notes or agent instructions instead.
- At most ten, and in order of importance?
- Is a principle with **weak evidence** (only secondary sources read, or contested) disclosed as such in the report?

## Report

Conclusion first; in chat, prefer bullets over tables.

1. What changed — the principle number and its new sentence.
2. Evidence — how many sources, with short quotes.
3. What was not read, and where evidence is weak.
4. Value questions, if any, with a recommendation.
5. One next action.

When the user asks to see the whole set, show `PRINCIPLES.md` verbatim.

## First run

1. Draft 5–9 principles for the user's domain from widely cited sources (academic or industry standards). Only include ones you can source.
2. Format them by the rules above and write `PRINCIPLES.md`, `process.md`, and `inputs.md` (record the sources as the first input).
3. Ask the user only two things: what belongs in the #1 slot, and which dimension is missing.
4. From then on, run the input loop above whenever the user brings something.
