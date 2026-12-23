# P0 Root: entries under no project

Rendered 2026-12-23 18:50 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence **immediate** · Triage types **bug,enhancement,research** · PR setting **off** · Window _next_ (machine) · Max runs **14** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (4)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Run the tests the farm skips beside the farm run, one subtest at a time, and take the typing study out of the landing gate**<br>• A landing gate waits 40 to 56 seconds after the farm part, mostly for tests the farm cannot run | [`farm-skips-run-beside-farm`](design-farm-skips-run-beside-farm.md) | darn · solid | landing · Finalize | neve | `A [1]` | 47m<br>47m | gate, farm |
| T3 | **A new project starts with pull requests off**<br>• lym beam create writes beam.pull_request off in the new beam, so its task landings open no pull requests until the operator turns them on | [`beam-starts-pr-off`](design-beam-starts-pr-off.md) | darn · light | Code-Burler-Fix | neve | `A [1]` | 10m<br>10m | workspaces, config |
| T4 | **Sharpen the rewrite worker prompt for the code rounds**<br>• lym rewrite gives its short and long workers six points the pilot found that Haiku needs, and each round its own default context rate | [`rewrite-worker-points`](design-rewrite-worker-points.md) | darn · light | Code-Burler-Review | neve | `A [1]` | 3m<br>3m | stencil |
| T9 | **Try the comment rewrite on internal/termwindow**<br>• A trial of lym rewrite on one small package, with the operator, before the whole repository<br>• `sampler: code_review false` | [`rewrite-trial`](design-rewrite-trial.md) | sampler | Sampler-Session | neve | `B [2]` | 1h<br>1h |  |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | **Refuse plain git push by a run's agents, since lym pushes their commits with the secret check**<br>• A plain git push by an agent passes no secret check | [`run-agents-push-through-lym`](design-run-agents-push-through-lym.md) | darn · solid | T5 |  |  | 1h<br>1h | process, stencil, fabric |

## Layer B (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Judge a review fork by what changed in the target, not by reading its shell commands**<br>• The audit of a fork git commands halts runs over harmless tests in a throwaway repository | [`fork-git-audit-by-result`](design-fork-git-audit-by-result.md) | darn · solid | T10 |  |  | 58m<br>58m | burler, stencil |
| T7 | **Check help text length and test counts before a writer commits**<br>• A quick check beside lint-comments for the two static limits that cost runs a fixer or a halt | [`lint-static-limits-before-commit`](design-lint-static-limits-before-commit.md) | darn · light | T11 |  |  | 2h<br>47m | loom, gate, darn |

## Layer F (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T32 | **Name the scribe Rust skills in the Rust preset**<br>• Scribe now ships rust-code and rust-testing, and the Rust preset names no skills | [`rust-preset-skills`](design-rust-preset-skills.md) | darn · light | T5<br>T28<br>T29<br>T30<br>T31 |  |  | 4h<br>4h | profiles, docs |

## Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | `draft` **Measure the local run of the tests a farm skips on two landing gates after installing the change**<br>• Read two landing gates after the install and compare the skipped tests with the figures from before the change | [`farm-skips-run-b-followup-0332a0`](design-farm-skips-run-b-followup-0332a0.md) | darn · research | T2 |  |  | 2m<br>1m | gate, farm |

## Operator steps (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U1 |  | **On Septim: run a memory test, urgent after a second compiler crash**<br>• A Go toolchain crash on Septim looks like a single-bit memory error; a memory test while the farm is idle settles it | [`septim-memory-test`](design-septim-memory-test.md) |  | 4h<br>59m | farm |

## Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  | 2w<br>18m | codex, shuttle |
