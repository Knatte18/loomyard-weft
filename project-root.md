# P0 Root: entries under no project

Rendered 2026-12-23 18:06 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence **immediate** · Triage types **bug,enhancement,research** · PR setting **off** · Window _next_ (machine) · Max runs **14** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (5)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Refuse the push of a task branch that adds a secret file**<br>• Only planned batches and lym own commits are checked for secret files; darn writers and fixers commit and push unchecked. | [`secret-files-in-code-commits`](design-secret-files-in-code-commits.md) | darn · solid | Code-Burler-Fix | neve | `B [2]` | 2h<br>2h | fabric |
| T4 | **Gate outputs that leave agents guessing: cost baseline, tier 3 output rows, validate-plan slot fallback**<br>• Make three gate outputs state what an agent now learns by an extra run | [`gate-outputs-agents-guess-at`](design-gate-outputs-agents-guess-at.md) | darn | landing · Finalize | neve | `A [1]` | 3d<br>3d | gate, loom, dotnet |
| T6 | **Stop Code-Review from reviewing the change description that Describe writes anew**<br>• Drop the description bullets from the code review rubric, and give Describe the list of changed tests left unrun | [`code-review-skips-description`](design-code-review-skips-description.md) | darn · light | Code-Burler-Fix | neve | `A [1]` | 1h<br>1h | loom, landing, stencil |
| T9 | **Try the comment rewrite on internal/termwindow**<br>• A trial of lym rewrite on one small package, with the operator, before the whole repository<br>• `sampler: code_review false` | [`rewrite-trial`](design-rewrite-trial.md) | sampler | Sampler-Session | neve | `B [2]` | 27m<br>27m |  |
| T12 | **Size the blocks of lym rewrite from the context earlier workers used**<br>• lym rewrite check stores each measured peak, and divide takes its rate from them in place of a flag set by hand | [`rewrite-rate-from-pilot`](design-rewrite-rate-from-pilot.md) | darn · light | Darn-Write | neve | `A [1]` | 2m<br>2m | cli |

## Layer A (3)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Run the tests the farm skips beside the farm run, one subtest at a time, and take the typing study out of the landing gate**<br>• A landing gate waits 40 to 56 seconds after the farm part, mostly for tests the farm cannot run | [`farm-skips-run-beside-farm`](design-farm-skips-run-beside-farm.md) | darn · solid | T4 |  |  | 4m<br>4m | gate, farm |
| T8 | **Card gate: stale fixer reply, unformatted fixer output and an early test-count budget finding** | [`card-gate-stale-fixer-reply`](design-card-gate-stale-fixer-reply.md) | darn · solid | T4 |  |  | 3d<br>28m | gate, weaver |
| T10 | **Refuse plain git push by a run's agents, since lym pushes their commits with the secret check**<br>• A plain git push by an agent passes no secret check | [`run-agents-push-through-lym`](design-run-agents-push-through-lym.md) | darn · solid | T3<br>T5<br>T6 |  |  | 24m<br>23m | process, stencil, fabric |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Judge a review fork by what changed in the target, not by reading its shell commands**<br>• The audit of a fork git commands halts runs over harmless tests in a throwaway repository | [`fork-git-audit-by-result`](design-fork-git-audit-by-result.md) | darn · solid | T6<br>T10 |  |  | 14m<br>14m | burler, stencil |

## Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **Check help text length and test counts before a writer commits**<br>• A quick check beside lint-comments for the two static limits that cost runs a fixer or a halt | [`lint-static-limits-before-commit`](design-lint-static-limits-before-commit.md) | darn · light | T8<br>T11 |  |  | 1h<br>3m | loom, gate, darn |

## Layer G (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T32 | **Name the scribe Rust skills in the Rust preset**<br>• Scribe now ships rust-code and rust-testing, and the Rust preset names no skills | [`rust-preset-skills`](design-rust-preset-skills.md) | darn · light | T5<br>T28<br>T29<br>T30<br>T31 |  |  | 4h<br>3h | profiles, docs |

## Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T13 | `draft` **lym rewrite: let the coordinator start its leads, ask how many, and check their skills**<br>• The coordinator spec and the shell rule disagree on background starts, and nothing asks for the number of leads | [`rewrite-leads-start-safely`](design-rewrite-leads-start-safely.md) | darn · light | T12 |  |  | 0m<br>0m | cli, stencil |

## Operator steps (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U1 |  | **On Septim: run a memory test, urgent after a second compiler crash**<br>• A Go toolchain crash on Septim looks like a single-bit memory error; a memory test while the farm is idle settles it | [`septim-memory-test`](design-septim-memory-test.md) |  | 3h<br>15m | farm |

## Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  | 2w<br>22h | codex, shuttle |
