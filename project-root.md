# P0 Root: entries under no project

Rendered 2026-12-23 16:49 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence **immediate** · Triage types **bug,enhancement,research** · PR setting **off** · Window _next_ (machine) · Max runs **14** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (4)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Batch the landings that still land alone, and hold the landing lock through a farm outage**<br>• Close the two gaps landing-batch-keeps-place left that make waiting runs gate again | [`landing-solo-paths-and-outage`](design-landing-solo-paths-and-outage.md) | darn | Darn-Write | neve | `B [2]` | 3d<br>1h | landing, gate, loom |
| T4 | **Gate outputs that leave agents guessing: cost baseline, tier 3 output rows, validate-plan slot fallback**<br>• Make three gate outputs state what an agent now learns by an extra run | [`gate-outputs-agents-guess-at`](design-gate-outputs-agents-guess-at.md) | darn | Darn-Write | neve | `B [2]` | 3d<br>3d | gate, loom, dotnet |
| T10 | **Run the release gate before a deploy installs anything**<br>• A deploy installs lym first and tests it after, so a red release gate leaves this machine on an unsigned lym that the farm refuses. Test first, then install and sign. | [`deploy-gate-before-install`](design-deploy-gate-before-install.md) | darn · light | Code-Burler-Fix | neve | `B [2]` | 20m<br>20m | deploy, gate, farm |
| T15 | **Recover a stalled hosted pusher inside the dobby** | [`dobby-pass-wave-followup-ac39a7`](design-dobby-pass-wave-followup-ac39a7.md) | darn · solid | Code-Burler-Review | neve | `B [2]` | 3d<br>1d | dobby, fabric |

## Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Refuse the push of a task branch that adds a secret file**<br>• Only planned batches and lym own commits are checked for secret files; darn writers and fixers commit and push unchecked. | [`secret-files-in-code-commits`](design-secret-files-in-code-commits.md) | darn · solid | T9<br>T15<br>T20<br>T23 |  |  | 57m<br>56m | fabric |
| T8 | **Card gate: stale fixer reply, unformatted fixer output and an early test-count budget finding** | [`card-gate-stale-fixer-reply`](design-card-gate-stale-fixer-reply.md) | darn · solid | T4<br>T9 |  |  | 3d<br>1h | gate, webster |

## Layer E (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T32 | **Name the scribe Rust skills in the Rust preset**<br>• Scribe now ships rust-code and rust-testing, and the Rust preset names no skills | [`rust-preset-skills`](design-rust-preset-skills.md) | darn · light | T5<br>T28<br>T29<br>T30<br>T31 |  |  | 2h<br>2h | profiles, docs |

## Draft (3)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | `draft` **Retro script: read the transcripts of every account, and fail when it finds none**<br>• The retro script misses sessions under numbered accounts and still exits 0 | [`retro-reads-every-account`](design-retro-reads-every-account.md) | darn · light | T9 |  |  | 0m<br>0m | tools |
| T6 | `draft` **Stop Code-Review from reviewing the change description that Describe writes anew**<br>• Drop the description bullets from the code review rubric, and give Describe the list of changed tests left unrun | [`code-review-skips-description`](design-code-review-skips-description.md) | darn · light | T9<br>T1 |  |  | 0m<br>0m | loom, landing, stencil |
| T7 | `draft` **Check help text length and test counts before a writer commits**<br>• A quick check beside lint-comments for the two static limits that cost runs a fixer or a halt | [`lint-static-limits-before-commit`](design-lint-static-limits-before-commit.md) | darn · light | T8 |  |  | 0m<br>0m | loom, gate, darn |

## Operator steps (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U1 |  | **On Septim: run a memory test**<br>• A Go toolchain crash on Septim looks like a single-bit memory error; a memory test while the farm is idle settles it | [`septim-memory-test`](design-septim-memory-test.md) |  | 2h<br>2h | farm |

## Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  | 2w<br>21h | codex, shuttle |

## Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **Decide on the findings of the test cut fault study**<br>• Test rows for the gaps the test cut fault study found | [`test-cut-fault-study-decisions`](design-test-cut-fault-study-decisions.md) |  | 1h<br>11m |  |
