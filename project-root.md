# P0 Root: entries under no project

Rendered 2026-12-26 10:18 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence **immediate** · Triage types **bug,enhancement,research** · PR setting **off** · Window _next_ (machine) · Max runs **14** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (4)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Shorten the pattern background files and rewrite them to the scribe rules**<br>• Keep rule, reason, exceptions and enforcing test; cut the rest, and cap the size of a background file | [`pattern-shorten`](design-pattern-shorten.md) | darn · solid | landing · Finalize | neve | `A [1]` | 42m<br>42m | pattern, docs |
| T4 | **Name swappable parameters in the C# numerics lens and describe CA1502**<br>• A lens line on arguments that can change places, and a doc section on .NET's complexity rule | [`swappable-params-lens-ca1502`](design-swappable-params-lens-ca1502.md) | darn · light | starting · Open-Window | neve |  | 1m<br>1m | lenses, dotnet, docs |
| T14 | **Fix the causes of the tests that failed and then passed at landing**<br>• Read the landings' flaky lists since the last round and fix the most frequent | [`flaky-tests-weekly-2026w52`](design-flaky-tests-weekly-2026w52.md) | darn · light | starting · Open-IDE | neve |  | 0m<br>0m | testkit, gate |
| T15 | **Check the docs against the code**<br>• Correct what docs say wrongly about code that changed since the last check | [`docs-check-monthly-202612`](design-docs-check-monthly-202612.md) | darn · light | starting · Worktree-Create | neve |  | 0m<br>0m | docs |

## Ready (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T13 | **Leave out darn prompt passages that cannot apply to the run**<br>• Render measurement, .NET and test rules only for a run they can apply to | [`darn-prompt-fitting-passages`](design-darn-prompt-fitting-passages.md) | darn · light |  | 1 |  | 1m<br>1m | darn, stencil |
| T16 | **Settle the oldest studies that still stand open**<br>• Set the status of at most ten open reports, and gather the choices that are left in one note | [`open-studies-monthly-202612`](design-open-studies-monthly-202612.md) | darn · light |  | 2 |  | 0m<br>0m | docs |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T9 | **State the threat model on one page**<br>• docs/security.md says what lym defends against, what it does not, and which risks are accepted | [`security-threat-model-page`](design-security-threat-model-page.md) | darn · light | T1 |  |  | 1m<br>1m | docs, pattern |

## Operator steps (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U1 |  | **On Septim: run a memory test, programs have crashed there on both CPUs**<br>• A Go toolchain crash on Septim looks like a single-bit memory error; a memory test while the farm is idle settles it | [`septim-memory-test`](design-septim-memory-test.md) |  | 2d<br>22h | farm |

## Enhancements (4)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  | 2w<br>2d | codex, shuttle |
| E2 |  | **Fix the causes of the tests that failed and then passed at landing**<br>• Read the landings' flaky lists since the last round and fix the most frequent | [`flaky-tests-weekly`](design-flaky-tests-weekly.md) |  | 1m<br>1m | testkit, gate |
| E3 |  | **Check the docs against the code**<br>• Correct what docs say wrongly about code that changed since the last check | [`docs-check-monthly`](design-docs-check-monthly.md) |  | 1m<br>1m | docs |
| E4 |  | **Settle the oldest studies that still stand open**<br>• Set the status of at most ten open reports, and gather the choices that are left in one note | [`open-studies-monthly`](design-open-studies-monthly.md) |  | 1m<br>1m | docs |

## Features (2)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| F2 |  | `parked` **Clean up the sandbox repositories, best as one**<br>• **Parked**: not now (operator, 2026-12-25)<br>• Several sandbox hubs hold trials today; clean them up and merge them into one where that works | [`sandbox-repos-merge`](design-sandbox-repos-merge.md) | F4 |  | 14h<br>14h | testkit |
| F4 |  | `parked` **One hub supports several languages**<br>• **Parked**: the study comes first, then it is planned with the operator (operator, 2026-12-25)<br>• Each test tier gets its own language and build, so a change runs only the tests it reaches in each language | [`hub-several-languages`](design-hub-several-languages.md) |  |  | 14h<br>14h | gate, config, farm |
