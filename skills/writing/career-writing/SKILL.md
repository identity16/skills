---
name: career-writing
description: Write and refine resumes, career descriptions, annual or half-year performance self-reviews, and work retrospectives, one item at a time, from facts checked against the original notes, code, and PRs. Also cross-checks a resume against a job posting and typesets it as a PDF with every page inspected. Use when the user wants to write, tighten, or fact-check a document about their own work ("help me with my resume", "write my self-review", "organize what I did this year", "does my resume fit this job posting?", "export my resume as a PDF", "이력서 써줘", "이력서 다듬어줘", "경력기술서 정리해줘", "본인평가 정리해줘", "올해 업무 정리해줘", "공고에 맞춰 크로스체크해줘", "이력서 PDF 다시 뽑아줘").
metadata:
  tested-with: Gemini Neon High
---

# career-writing

A career document is a set of claims its author will have to defend, in an interview or a review. So the order is fixed: verify the facts, agree on each item with the user, then finish for the reader at hand.

Start from whatever the user has: nothing, an old resume, or a finished draft that only needs one bullet fixed or a PDF. Do only the part they asked for, but never skip verification for a claim you write or change.

The style rules below are defaults. When the user states a preference or has already confirmed a passage, that wins.

## 1. Verify facts and credit before drafting

Do not trust the numbers or wording in an earlier resume or self-review. They are summaries of summaries.

- **Go to the original record**: project notes, decision logs, the code itself, and commit and PR history (author, reviewers, merge date). Read only; change nothing in those projects.
- **Separate the user's contribution from the team's.** Flag, before drafting, anything the user could not explain first-hand: a team-wide result, a part a colleague or another team shipped, work from different periods merged into one claim.
- **Check what each metric measures**: denominator, period, and method. "Cost per run" is not "cost per day", one category of PRs is not all PRs, and an early cohort is not the steady state.
- **Mark what you could not verify** and ask the user. Never fill a gap with a plausible number or motive.

Report the findings briefly: what holds, what needs rewording, what should go.

## 2. Work one item at a time

Never draft and settle the whole document in one go. A typical order:

- **Resume or career description**: core keywords → two-sentence introduction → overall structure → featured projects, one at a time and bullet by bullet → other experience → earlier jobs, skills, education.
- **Performance self-review**: full inventory of the period's work → a few main themes → each item, bullet by bullet.

For each item, propose wording, say in a line or two what was off and why this fixes it, and wait.

- **Move on only when the user explicitly confirms.** A question, a partial comment, or a new detail is not confirmation; revise the same item and show it again.
- **Turn spoken context into written prose.** When the user explains something in conversation, do not paste their phrasing in, and do not compress it until details vanish. Keep every fact and rewrite it in the document's tone.
- **Leave confirmed text alone.** If a later finding contradicts it, say so and ask rather than editing it silently.
- **When an item keeps feeling off next to the confirmed ones, hold a three-view blind debate.** Judge it separately as a hiring or review panelist, a style editor, and a career strategist. Give each view the item and the confirmed text, but not the others' opinions or your own favorite. Use separate subagents if the environment has them, otherwise three independent passes. Then compare, narrow down the cause, and bring the user one recommendation with any disagreement that remains.

## 3. Style, structure, and metrics

**Project header**: title and period only, in one date format throughout (`2024.03 – 2024.09`). No role subtitle.

**Introduction, two sentences**: first why the work was needed (the situation and the problem), then the direction taken and the result.

**Bullets**: two or three per item, two or three sentences each.

- **Purpose before means**: "To keep one failed step from blocking checkout, split payment and stock updates into separate jobs", not "Introduced a job queue, which improved checkout".
- **Plain verbs and concrete facts.** Cut abstract slogans, translated-sounding phrases, stacked modifiers, and filler connectives ("furthermore", "in addition"). Go easy on parentheses, and avoid code formatting and decorative quotes in prose.
- **No boasting**: drop "single-handedly", "formidable challenge", and the like.
- **No defensive padding** either: a reflexive "together with the team" blurs the contribution as much as an inflated "led" does. Pick the verb that states exactly what the user did.

**Metrics**: keep a number only if it directly proves the impact or gives a sense of scale the reader needs.

- Write the result line dry, with no commentary: `Median build time 12 min → 4 min`.
- Drop indirect metrics and ones with an easy counterargument. A higher merge rate after approval rules were loosened proves little.

## 4. Fit the reader

### Resume or career description (outside readers)

- **Translate internal language.** Replace project code names, team jargon, and in-house tool names with words an outsider understands at once: "an in-house UI framework", not its name.
- **Cross-check against the job posting** when there is one. Map each requirement to evidence in the document, then report what is covered, what is present but buried, and what is missing. Reorder or reword real experience; never invent a match.
- **Other experience** holds only what the featured projects do not already show, such as fundamentals and working style. Choose from a full inventory, not from memory. If year tags make the list look lopsided and add nothing, drop them.
- **Skills** go after Experience and above Education by default, so that a featured project is visible on the first screen.

### Annual or half-year performance review (inside readers)

- **Separate projects from small notes.** One-off chores and minor operations go in their own list, not among the projects.
- **Make the timeline visible**: order projects by when they ran, so the sequence is clear at a glance.
- **Keep internal evidence**: domain terms, project names, and links to PRs, tickets, and results stay, because these readers can follow them.
- The rules on verification, credit, and exaggeration apply unchanged.

## 5. Typeset and inspect the PDF

Only when the user wants a PDF. Layout is a separate job from writing: **do not change a word or a link of the confirmed text.** If a line does not fit, adjust the layout, or ask.

- **Pages**: agree on paper size and page count (for a detailed career description, A4 and about four pages is a reasonable start). Balance the pages and avoid a mostly empty last one.
- **Type**: embed a font that covers the document's language. Start around 9.5–10pt with 1.55–1.6 line height.
- **Line breaks**: for Korean, set `word-break: keep-all` so words are not split mid-word. Check that long URLs still wrap.
- **Page breaks**: `break-after: avoid` on headings and introductions, `break-inside: avoid` on bullets, so no heading is stranded and no bullet is cut in half.

Then check the actual output, not the source:

1. Render **every page** to an image and look at each one for clipping, stranded headings, split words, missing glyphs, and uneven whitespace. If you cannot view images, say so and ask the user to check the pages.
2. Extract the PDF's text and compare it with the source, ignoring only whitespace and markup, to confirm that no characters were lost or changed.
3. Compare the PDF's link targets with the source's, one to one.

Fix and repeat until all three pass, then show the user the pages along with the file.

## Guardrails

- Save drafts and PDFs where the user keeps their own documents, never in a project you read for evidence.
- Nothing in the document mentions this skill or how the text was produced.
- Do not submit, send, or publish the document; the user does that.
