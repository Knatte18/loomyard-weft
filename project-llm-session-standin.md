# P1 A recorded LLM-session stand-in, llmrec, and the landing queue's session rows on it

Rendered 2026-11-30 06:55 UTC; every age below is as of then.
Under: [Board](README.md).

[`llm-session-standin`](design-llm-session-standin.md) · Age 16h · Owner `neve`

Groups the entries filed from the Sketch `recorded-llm-session-standin`: llmrec-kit-seams, llmrec-landing-scenarios, queue-rows-on-llmrec, llmrec-docs-patterns.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **llmrec kit, its engine and runner seams, and the conflict-resolved scenario in mergeresolve** | [`llmrec-kit-seams`](design-llmrec-kit-seams.md)<br>[Sketch](decision-llmrec-kit-seams.md) | jacquard · solid | Plan-Burler-Review | neve | 16h<br>16h | testkit, claude, shuttle, landing |

## Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **The fixer-fixed, fixer-spent and fix-review-rejected scenarios, recorded and replayed in landingshed** | [`llmrec-landing-scenarios`](design-llmrec-landing-scenarios.md)<br>[Sketch](decision-llmrec-landing-scenarios.md) | darn · light | T2 | after T2 | 16h<br>16h | testkit, landing |
| T10 | **The inventory docs and three PATTERN backgrounds name llmrec; a board note lists the session fakes left** | [`llmrec-docs-patterns`](design-llmrec-docs-patterns.md)<br>[Sketch](decision-llmrec-docs-patterns.md) | darn · docs | T2 | after T2 | 16h<br>16h | docs, pattern |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **The landing queue's session-turn rows drive the real resolver and seats over llmrec worlds** | [`queue-rows-on-llmrec`](design-queue-rows-on-llmrec.md)<br>[Sketch](decision-queue-rows-on-llmrec.md) | darn · light | T3 | after T3 | 16h<br>16h | loom |
