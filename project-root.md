# P0 Root: entries under no project

Rendered 2026-12-23 19:48 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence **immediate** · Triage types **bug,enhancement,research** · PR setting **off** · Window _next_ (machine) · Max runs **14** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Actions: a board entry that runs a named script, such as a deploy, once the tasks it waits on have landed**<br>• A kind of its own on the board for scripts named in the hub config: it waits through depends_on, starts by itself, tells the orch how it went, and other entries can wait on it | [`script-entries`](design-script-entries.md) | motif · solid | Discussion-Burler-Review | neve | `A [1]` | 33m<br>31m | landing, dobby, board, batten |
| T7 | **Check help text length and test counts before a writer commits**<br>• A quick check beside lint-comments for the two static limits that cost runs a fixer or a halt | [`lint-static-limits-before-commit`](design-lint-static-limits-before-commit.md) | darn · light | Code-Burler-Fix | neve | `A [1]` | 2h<br>1h | loom, gate, darn |

## Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | **Refuse plain git push by a run's agents, since lym pushes their commits with the secret check**<br>• A plain git push by an agent passes no secret check | [`run-agents-push-through-lym`](design-run-agents-push-through-lym.md) | darn · solid | T5 |  |  | 2h<br>2h | process, stencil, fabric |
| T11 | **A run's second stop posts the first stop's question**<br>• After a resume, the post for a new halt at Finalize repeated the question and options of the settled one | [`stop-question-stale`](design-stop-question-stale.md) | darn · light | T7 |  |  | 1m<br>1m | shed, loom |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Judge a review fork by what changed in the target, not by reading its shell commands**<br>• The audit of a fork git commands halts runs over harmless tests in a throwaway repository | [`fork-git-audit-by-result`](design-fork-git-audit-by-result.md) | darn · solid | T10 |  |  | 1h<br>1h | burler, stencil |

## Layer E (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T32 | **Name the scribe Rust skills in the Rust preset**<br>• Scribe now ships rust-code and rust-testing, and the Rust preset names no skills | [`rust-preset-skills`](design-rust-preset-skills.md) | darn · light | T5<br>T28<br>T29<br>T30<br>T31 |  |  | 5h<br>5h | profiles, docs |

## Layer F (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T9 | **A repository with no Go package yet fails the finalize gate**<br>• go vet ./... exits 1 when no package exists, so a new Go repository cannot land its first docs task | [`gate-no-go-package`](design-gate-no-go-package.md) | darn · solid | T32<br>T5<br>T28<br>T29<br>T31<br>T7<br>T3 |  |  | 1m<br>1m | gate, landing, profiles |

## Draft (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | `draft` `parked` **Finish the comment rewrite pilot: short again with the new points, then long**<br>• **Parked**: Waits for the deploy that installs 4c5459cd0; lift the park and release it right after that deploy (operator, 2026-12-23)<br>• The rest of rewrite-trial with the operator: approve the short and long rounds and the settings for the whole repository<br>• `sampler: code_review false` | [`rewrite-trial-rest`](design-rewrite-trial-rest.md) | sampler |  |  |  | 41m<br>41m |  |
| T6 | `draft` **Measure the local run of the tests a farm skips on two landing gates after installing the change**<br>• Read two landing gates after the install and compare the skipped tests with the figures from before the change | [`farm-skips-run-b-followup-0332a0`](design-farm-skips-run-b-followup-0332a0.md) | darn · research |  |  |  | 1h<br>59m | gate, farm |

## Operator steps (2)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| U1 |  | **On Septim: run a memory test, urgent after a second compiler crash**<br>• A Go toolchain crash on Septim looks like a single-bit memory error; a memory test while the farm is idle settles it | [`septim-memory-test`](design-septim-memory-test.md) |  |  | 5h<br>1h | farm |
| U2 |  | **Deploy lym so that the new rewrite pilot can start**<br>• Run ./update-plugins.sh from the prime once T8 has landed, then close this note | [`deploy-for-rewrite-pilot`](design-deploy-for-rewrite-pilot.md) | T8 |  | 0m<br>0m | deploy |

## Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  | 2w<br>1h | codex, shuttle |
