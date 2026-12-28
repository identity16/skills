---
name: codebase-principles
description: Assess a codebase against 30 principles covering code structure, static analysis, automated verification, and documentation. Use when the user asks for a codebase health assessment, wants to know where regressions can slip through, or asks "코드베이스 진단해줘" or "좋은 코드베이스 원칙으로 평가해줘".
references:
  - https://www.youtube.com/watch?v=O_zcc6Xl12g
---

# codebase-principles

Read [the Korean rubric](./principles.md). Its four layers draw on Lauren Tan’s Poteto Pyramid. The pre-merge review gate in the diagram is separate from the assessment.

1. State the scope. Cover all 30 principles unless the user asks for a narrower assessment.
2. Follow each principle’s measurement method. Cite the layer and principle number (e.g. L1.2), the measured value, and the evidence (`file:line`, command output, or a CI run). If evidence is missing, explain what would settle the question and leave the principle unrated.
3. Apply each principle’s own thresholds for **Good**, **Needs Improvement**, or **Poor**. Report each rating separately, without a total score. Lead with the most serious gaps, what could go wrong, and the fix suggested by the rubric.

Report in the conversation. Leave the target project unchanged and keep all assessment notes out of its files, commits, PRs, and issues.
