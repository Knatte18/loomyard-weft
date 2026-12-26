# P0 Root: entries under no project

Rendered 2026-12-26 10:44 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence **immediate** · Triage types **bug,enhancement,research** · PR setting **off** · Window _next_ (machine) · Max runs **14** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (5)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **Check whether a list of changed symbols would have caught missed defects**<br>• Judge past reviews before anything is built into the review prompts | [`changed-symbols-review-check`](design-changed-symbols-review-check.md) | darn · research | Darn-Write | neve | `A [1]` | 12m<br>12m | burler, quarry |
| T11 | **Settle where PATTERN texts and the code disagree**<br>• Decide the right side of each mismatch pattern-shorten left, and check two shortened rules | [`pattern-code-disagreements`](design-pattern-code-disagreements.md) | darn · solid | Darn-Write | neve | `A [1]` | 12m<br>12m | pattern |
| T13 | **Leave out darn prompt passages that cannot apply to the run**<br>• Render measurement, .NET and test rules only for a run they can apply to | [`darn-prompt-fitting-passages`](design-darn-prompt-fitting-passages.md) | darn · light | landing · Finalize | neve | `A [1]` | 27m<br>27m | darn, stencil |
| T14 | **Fix the causes of the tests that failed and then passed at landing**<br>• Read the landings' flaky lists since the last round and fix the most frequent | [`flaky-tests-weekly-2026w52`](design-flaky-tests-weekly-2026w52.md) | darn · light | Code-Burler-Fix | neve | `A [1]` | 26m<br>26m | testkit, gate |
| T18 | **Keep the view server port open while it replaces itself**<br>• The server closes its listener before the re-exec, so another process can take the port and open pages lose it | [`view-reexec-port-gap`](design-view-reexec-port-gap.md) | darn · light | Code-Burler-Review | neve | `A [1]` | 11m<br>10m | reconcile |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T17 | **Find why the relay once settled no accepted message at its start**<br>• A slackengine bridge test failed once and passed again; the cause was not found, and the test reads the machine own peer links | [`bridge-first-send-flake`](design-bridge-first-send-flake.md) | darn · light | T14 |  |  | 11m<br>10m | slack |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T16 | **Give a killed fixture process its own bound to disappear**<br>• A loomcli cleanup test allows a killed process only 100 ms to leave /proc, which a loaded machine exceeds | [`fixture-kill-wait-flake`](design-fixture-kill-wait-flake.md) | darn · light | T7 |  |  | 11m<br>11m | loom, testkit |

## Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **The failed-batch landing test fakes the seat engine**<br>• A fake added after the stand-in rule claimed an exception the rule does not state | [`bisect-test-fixer-fake`](design-bisect-test-fixer-fake.md) | darn · light | T14<br>T16 |  |  | 1m<br>1m | testkit |

## Operator steps (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U1 |  | **On Septim: run a memory test, programs have crashed there on both CPUs**<br>• A Go toolchain crash on Septim looks like a single-bit memory error; a memory test while the farm is idle settles it | [`septim-memory-test`](design-septim-memory-test.md) |  | 2d<br>23h | farm |
| U5 |  | **Accept or refuse each open risk in the threat model**<br>• docs/security.md lists fifteen open risks; each needs your yes or no | [`accept-open-security-risks`](design-accept-open-security-risks.md) |  | 20m<br>12m | docs |

## Enhancements (4)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  | 2w<br>2d | codex, shuttle |
| E2 |  | **Fix the causes of the tests that failed and then passed at landing**<br>• Read the landings' flaky lists since the last round and fix the most frequent | [`flaky-tests-weekly`](design-flaky-tests-weekly.md) |  | 27m<br>27m | testkit, gate |
| E3 |  | **Check the docs against the code**<br>• Correct what docs say wrongly about code that changed since the last check | [`docs-check-monthly`](design-docs-check-monthly.md) |  | 27m<br>27m | docs |
| E4 |  | **Settle the oldest studies that still stand open**<br>• Set the status of at most ten open reports, and gather the choices that are left in one note | [`open-studies-monthly`](design-open-studies-monthly.md) |  | 27m<br>27m | docs |

## Features (3)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **Decide whether to drop the changed-symbol list for review prompts**<br>• The study of 18 missed defects says no to building it | [`changed-symbols-6b5229-decisions`](design-changed-symbols-6b5229-decisions.md) | T8 |  | 0m<br>0m | burler, quarry |
| F2 |  | `parked` **Clean up the sandbox repositories, best as one**<br>• **Parked**: not now (operator, 2026-12-25)<br>• Several sandbox hubs hold trials today; clean them up and merge them into one where that works | [`sandbox-repos-merge`](design-sandbox-repos-merge.md) | F4 |  | 14h<br>14h | testkit |
| F4 |  | `parked` **One hub supports several languages**<br>• **Parked**: the study comes first, then it is planned with the operator (operator, 2026-12-25)<br>• Each test tier gets its own language and build, so a change runs only the tests it reaches in each language | [`hub-several-languages`](design-hub-several-languages.md) |  |  | 14h<br>14h | gate, config, farm |
