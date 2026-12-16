# P0 Root: entries under no project

Rendered 2026-12-16 13:48 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence **immediate** · Triage types **bug,enhancement,research** · PR setting **off** · Window _next_ (machine) · Max runs **3** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **Tear down a halted review's pair once its branch is gone** | [`review-branch-ow-followup-9b92b1`](design-review-branch-ow-followup-9b92b1.md) | darn · light | Code-Burler-Fix | neve | `B [2]` | 2h<br>2h | dobby, fabric |

## Ready (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Make the code rubric hold comments to scribe** | [`code-rubric-comments-scribe`](design-code-rubric-comments-scribe.md) | darn · light |  | 4 |  | 1h<br>1m | stencil, burler |
| T11 | **Keep a config write off the records push lock** | [`config-write-push-lock-wait`](design-config-write-push-lock-wait.md) | darn · light |  | 2 |  | 1h<br>1h | config |

## Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Fake farm end reads have no deadline; a hung row costs the 20 minute test timeout** | [`fake-farm-end-read-deadline`](design-fake-farm-end-read-deadline.md) | darn · light | T8 |  |  | 20h<br>19h | farm, testkit, gate |
| T14 | **Make fabric cleanup --remote list origin-only weft branches and count squash-merged branches as landed** | [`cleanup-remote-weft-only`](design-cleanup-remote-weft-only.md) | darn · solid | T6 |  |  | 45m<br>43m | fabric |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T15 | **Format after the gate passes, and remove unused C# imports in the same place** | [`format-after-gate-csharp-imports`](design-format-after-gate-csharp-imports.md) | darn · light | T8<br>T9<br>T1<br>T12 |  |  | 44m<br>43m | gate, dotnet |

## Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | `draft` **Cut creelcli tests to few broad flows within budget**<br>• Restructure internal/creelcli tests into fewer, broader tests, the tented smoke rigs as one flow on one hub, within the 60 s budget | [`creelcli-tests-broad`](design-creelcli-tests-broad.md) | darn · solid |  |  |  | 0m<br>0m | creel |

## Bugs (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B2 |  | **Keep the host wait from stalling every run under the remote-refs lock** | [`ls-remote-hang-holds-refs-lock`](design-ls-remote-hang-holds-refs-lock.md) |  | 55m<br>46m | fabric, batten |

## Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  | 10d<br>1d | codex, shuttle |
