---
type: prompt-log
owner: gordon-mills
started: 2026-11-09
---

# Prompt log

| Date | Tool | What I asked | What I got | What I did with it |
|---|---|---|---|---|
| 2026-11-09 | Claude (web) | How many beds of each crop to plant for best return (gave it the case data) | Brute-force solve of the full model: 10 tomato / 19 carrot / 28 mesclun, 3 workers | |
| 2026-11-29 | Claude (web) | Why my brief wouldn't commit; help with the brief | Formatting fixes; drafted the wording of the Hypothesis and "How I would know I was wrong" sections (the 15+ figure was its example), which I used. Core hypothesis was mine, from my 2026-11-01 brief | |
| 2026-11-29 | Claude (web) | Stage 1 critique prompt with my brief | Implicit assumptions, unsupported claims, three client questions; hypothesis only partly falsifiable (13–14 dead zone, no carrot/mesclun prediction) | |
| 2026-11-29 | Hypothese feedback |Tomato-and Mesclun heavy mix; the labor penalty does not close the revenue gap | Input changes that made the hypothesis more fluid

| 2026-12-11 | Claude (web) | Review my Ripple paper against the professor's feedback and the rubric; fix it, build the figures, restore my wording, format it for PDF, organize the repository | Four-page formatted paper with title page, two figures, Appendix A (inputs and sources) and references. About 35% of the final body is word for word from my earlier draft; Claude wrote the rest, including the break-even formula, sensitivity table, elasticity point, fee scenarios and stopping triggers | |

## Errors caught
- 2026-11-09 — solved using whole-worker costing; the case says Stage 2
  checks use hours-consumed costing. Re-run gave a different mix.
- 2026-11-29 — told me to save the brief in `perfect-competition/`; the
  stage page requires `docs/briefs/`.
- 2026-12-11 — Claude first said break-even volume growth could fall to
  10–15% if fixed costs shrank; with a 25% margin drop the floor is 33.3%.
  Caught by rechecking the arithmetic.
- 2026-12-11 — my 27.3% "optimistic" break-even figure did not fit a 25%
  margin drop. Replaced with the 33.3% floor. Caught by rebuilding the model.
- 2026-12-11 — my draft overstated the SEC v. Ripple outcome (the 2023 ruling
  was split; in 2025 the appeals were dismissed and the judgment stayed). Caught
  by checking the court order and the SEC release.
- 2026-12-11 — the 7.2% fee was labeled as World Bank data; the World Bank
  reports a national corridor, not Hawaiʻi. Relabeled as my estimate.
- 2026-12-13 - asked Claude to restore the template header and source lines; Claude added them
- 2026-12-13 - asked Claude to restore the template header and source lines; Claude added them
 - 2026-12-13 -created workbook using Claude and spec.md
- 2026-12-13 Had Claude verify my workbook functionality and audit completion
 - 2026-12-13 ChatGPT and Claude check spec for gaps, checked its logic against the targets, and built the workbook
