# P0 Root: entries under no project

Rendered 2026-12-23 17:42 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence **immediate** · Triage types **bug,enhancement,research** · PR setting **off** · Window _next_ (machine) · Max runs **14** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (5)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Batch the landings that still land alone, and hold the landing lock through a farm outage**<br>• Close the two gaps landing-batch-keeps-place left that make waiting runs gate again | [`landing-solo-paths-and-outage`](design-landing-solo-paths-and-outage.md) | darn | landing · Finalize | neve | `B [2]` | 3d<br>1h | landing, gate, loom |
| T2 | **Retro script: read the transcripts of every account, and fail when it finds none**<br>• The retro script misses sessions under numbered accounts and still exits 0 | [`retro-reads-every-account`](design-retro-reads-every-account.md) | darn · light | Code-Burler-Fix | neve | `B [2]` | 53m<br>53m | tools |
| T3 | **Refuse the push of a task branch that adds a secret file**<br>• Only planned batches and lym own commits are checked for secret files; darn writers and fixers commit and push unchecked. | [`secret-files-in-code-commits`](design-secret-files-in-code-commits.md) | darn · solid | Darn-Write | neve | `A [1]` | 1h<br>1h | fabric |
| T4 | **Gate outputs that leave agents guessing: cost baseline, tier 3 output rows, validate-plan slot fallback**<br>• Make three gate outputs state what an agent now learns by an extra run | [`gate-outputs-agents-guess-at`](design-gate-outputs-agents-guess-at.md) | darn | Code-Burler-Fix | neve | `B [2]` | 3d<br>3d | gate, loom, dotnet |
| T9 | **Try the comment rewrite on internal/termwindow**<br>• A trial of lym rewrite on one small package, with the operator, before the whole repository<br>• `sampler: code_review false` | [`rewrite-trial`](design-rewrite-trial.md) | sampler | Sampler-Session | neve | `B [2]` | 4m<br>4m |  |

## Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **Stop Code-Review from reviewing the change description that Describe writes anew**<br>• Drop the description bullets from the code review rubric, and give Describe the list of changed tests left unrun | [`code-review-skips-description`](design-code-review-skips-description.md) | darn · light | T1 |  |  | 53m<br>53m | loom, landing, stencil |
| T8 | **Card gate: stale fixer reply, unformatted fixer output and an early test-count budget finding** | [`card-gate-stale-fixer-reply`](design-card-gate-stale-fixer-reply.md) | darn · solid | T4 |  |  | 3d<br>4m | gate, weaver |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **Check help text length and test counts before a writer commits**<br>• A quick check beside lint-comments for the two static limits that cost runs a fixer or a halt | [`lint-static-limits-before-commit`](design-lint-static-limits-before-commit.md) | darn · light | T8 |  |  | 53m<br>53m | loom, gate, darn |

## Layer E (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T32 | **Name the scribe Rust skills in the Rust preset**<br>• Scribe now ships rust-code and rust-testing, and the Rust preset names no skills | [`rust-preset-skills`](design-rust-preset-skills.md) | darn · light | T5<br>T28<br>T29<br>T30<br>T31 |  |  | 3h<br>3h | profiles, docs |

## Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | `draft` **Refuse plain git push by a run's agents, since lym pushes their commits with the secret check**<br>• A plain git push by an agent passes no secret check | [`run-agents-push-through-lym`](design-run-agents-push-through-lym.md) | darn · solid | T3<br>T5<br>T6 |  |  | 0m<br>0m | process, stencil, fabric |

## Operator steps (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U1 |  | **On Septim: run a memory test**<br>• A Go toolchain crash on Septim looks like a single-bit memory error; a memory test while the farm is idle settles it | [`septim-memory-test`](design-septim-memory-test.md) |  | 3h<br>3h | farm |

## Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  | 2w<br>22h | codex, shuttle |

## Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **Decide on the findings of the test cut fault study**<br>• Test rows for the gaps the test cut fault study found | [`test-cut-fault-study-decisions`](design-test-cut-fault-study-decisions.md) |  | 1h<br>1h |  |
