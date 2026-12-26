# P0 Root: entries under no project

Rendered 2026-12-26 13:27 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence **immediate** · Triage types **bug,enhancement,research** · PR setting **off** · Window _next_ (machine) · Max runs **14** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Let Describe read the earlier description it replaces**<br>• The prompt lists no earlier description, so the agent stops to ask for it | [`describe-reads-earlier-text`](design-describe-reads-earlier-text.md) | darn · light | landing · Finalize | neve | `A [1]` | 2h<br>2h | landing, stencil |

## Operator steps (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U5 |  | **Accept or refuse each open risk in the threat model**<br>• docs/security.md lists fifteen open risks; each needs your yes or no | [`accept-open-security-risks`](design-accept-open-security-risks.md) |  | 3h<br>2h | docs |

## Bugs (8)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **Run halts blocked for a human when the farm can give no verdict**<br>• A run halts for a human when the farm can give no verdict, instead of waiting for the farm and re-running the gate | [`farm-no-verdict-wait`](design-farm-no-verdict-wait.md) |  | 0m<br>0m | gate, farm, loom |
| B2 |  | **Test budget finding stops runs on packages whose tests they did not edit**<br>• A noisy CPU figure on a package with unedited tests can stop a run; b8f664df9 covers only CPU-only rises on a WSL or unknown farm | [`cpu-budget-noise-halts-run`](design-cpu-budget-noise-halts-run.md) |  | 0m<br>0m | gate, farm |
| B3 |  | **gate test's cold fixer commits on the caller's branch unannounced**<br>• The cold fixer of gate test commits on the caller branch, which neither the spawn prompt nor the gate help says | [`gate-fixer-commit-unannounced`](design-gate-fixer-commit-unannounced.md) |  | 0m<br>0m | gate, stencil |
| B4 |  | **Cold fixer reply claims every failure fixed when some were not**<br>• A cold fixer reply claimed every failure fixed when some were not; the gate labels the reply as older than its re-run but does not check the claim | [`cold-fixer-false-all-fixed`](design-cold-fixer-false-all-fixed.md) |  | 0m<br>0m | gate |
| B5 |  | **quarry move refuses a destination under .scratch**<br>• lym quarry move refuses a destination under the .scratch link, so a dropped span goes through a throwaway file in a package | [`quarry-move-scratch-destination`](design-quarry-move-scratch-destination.md) |  | 0m<br>0m | quarry |
| B6 |  | **Tackler cannot judge a stop at a detached chain commit**<br>• The Finalize halt from files a batch gate rewrote is fixed by 54a7eba4d; the tackler still refuses a stop whose HEAD is detached | [`tackler-detached-chain-head`](design-tackler-detached-chain-head.md) |  | 0m<br>0m | landing, shed |
| B7 |  | **Verify-budget halt reason cuts off the finding and carries a stranded second way forward**<br>• A verify-budget halt reason cuts off the finding and carries two ways forward | [`budget-halt-reason-truncated`](design-budget-halt-reason-truncated.md) |  | 0m<br>0m | gate, darn |
| B8 |  | **A Go toolchain crash on a farm machine fails the gate call**<br>• A go vet crash in go/types on a farm machine failed the call; the toolchain-crash check matches only compiler, linker and assembler frames | [`vet-toolchain-crash-unseen`](design-vet-toolchain-crash-unseen.md) |  | 0m<br>0m | gate, farm |

## Enhancements (7)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  | 2w<br>2h | codex, shuttle |
| E2 |  | **Fix the causes of the tests that failed and then passed at landing**<br>• Read the landings' flaky lists since the last round and fix the most frequent | [`flaky-tests-weekly`](design-flaky-tests-weekly.md) |  | 3h<br>3h | testkit, gate |
| E3 |  | **Check the docs against the code**<br>• Correct what docs say wrongly about code that changed since the last check | [`docs-check-monthly`](design-docs-check-monthly.md) |  | 3h<br>3h | docs |
| E4 |  | **Settle the oldest studies that still stand open**<br>• Set the status of at most ten open reports, and gather the choices that are left in one note | [`open-studies-monthly`](design-open-studies-monthly.md) |  | 3h<br>3h | docs |
| E5 |  | **Gate refuses a run session's tier 3 call that names one test**<br>• Let a run session make a tier 3 call whose filter names exactly one fully qualified test | [`run-one-named-tier3-test`](design-run-one-named-tier3-test.md) |  | 0m<br>0m | gate |
| E6 |  | **A task session cannot add or remove a throwaway worktree in the sandbox hub**<br>• A task session cannot add or remove a throwaway worktree in a sandbox hub, and entries do not learn of the limit | [`sandbox-worktree-from-task`](design-sandbox-worktree-from-task.md) |  | 0m<br>0m | fabric, board |
| E7 |  | **No verb reports a gate call's send time or packages sent**<br>• No verb reports the send time and packages sent of a gate call | [`report-gate-send-figures`](design-report-gate-send-figures.md) |  | 0m<br>0m | gate, farm |

## Features (2)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| F2 |  | `parked` **Clean up the sandbox repositories, best as one**<br>• **Parked**: not now (operator, 2026-12-25)<br>• Several sandbox hubs hold trials today; clean them up and merge them into one where that works | [`sandbox-repos-merge`](design-sandbox-repos-merge.md) | F4 |  | 17h<br>17h | testkit |
| F4 |  | `parked` **One hub supports several languages**<br>• **Parked**: the study comes first, then it is planned with the operator (operator, 2026-12-25)<br>• Each test tier gets its own language and build, so a change runs only the tests it reaches in each language | [`hub-several-languages`](design-hub-several-languages.md) |  |  | 17h<br>17h | gate, config, farm |
