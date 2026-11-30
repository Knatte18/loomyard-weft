# P1 A recorded LLM-session stand-in, llmrec, and the landing queue's session rows on it

Rendered 2026-11-30 07:10 UTC; every age below is as of then.
Under: [Board](README.md).

[`llm-session-standin`](design-llm-session-standin.md) · Age 17h · Owner `neve`

Groups the entries filed from the Sketch `recorded-llm-session-standin`: llmrec-kit-seams, llmrec-landing-scenarios, queue-rows-on-llmrec, llmrec-docs-patterns.

## Operator decision (2026-11-30)

Only `llmrec-kit-seams` runs now. `llmrec-landing-scenarios`, `queue-rows-on-llmrec` and `llmrec-docs-patterns` stay draft
until the operator has seen what the kit and its mergeresolve recording give, and decides whether the rest is worth its cost.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **llmrec kit, its engine and runner seams, and the conflict-resolved scenario in mergeresolve** | [`llmrec-kit-seams`](design-llmrec-kit-seams.md)<br>[Sketch](decision-llmrec-kit-seams.md) | jacquard · solid | Plan-Burler-Fix | neve | 17h<br>17h | testkit, claude, shuttle, landing |

## Draft (3)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | `draft` **The fixer-fixed, fixer-spent and fix-review-rejected scenarios, recorded and replayed in landingshed** | [`llmrec-landing-scenarios`](design-llmrec-landing-scenarios.md)<br>[Sketch](decision-llmrec-landing-scenarios.md) | darn · light | T2 |  | 17h<br>17h | testkit, landing |
| T5 | `draft` **The landing queue's session-turn rows drive the real resolver and seats over llmrec worlds** | [`queue-rows-on-llmrec`](design-queue-rows-on-llmrec.md)<br>[Sketch](decision-queue-rows-on-llmrec.md) | darn · light | T3 |  | 17h<br>17h | loom |
| T10 | `draft` **The inventory docs and three PATTERN backgrounds name llmrec; a board note lists the session fakes left** | [`llmrec-docs-patterns`](design-llmrec-docs-patterns.md)<br>[Sketch](decision-llmrec-docs-patterns.md) | darn · docs | T2 |  | 17h<br>17h | docs, pattern |
