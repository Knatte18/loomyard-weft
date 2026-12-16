# P0 Root: entries under no project

Rendered 2026-12-16 16:44 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence **immediate** · Triage types **bug,enhancement,research** · PR setting **off** · Window _next_ (machine) · Max runs **9** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (4)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Fake farm end reads have no deadline; a hung row costs the 20 minute test timeout** | [`fake-farm-end-read-deadline`](design-fake-farm-end-read-deadline.md) | darn · light | Code-Burler-Fix | neve | `A [1]` | 22h<br>22h | farm, testkit, gate |
| T5 | **Cut creelcli tests to few broad flows within budget**<br>• Restructure internal/creelcli tests into fewer, broader tests, the tented smoke rigs as one flow on one hub, within the 60 s budget | [`creelcli-tests-broad`](design-creelcli-tests-broad.md) | darn · solid | landing · Finalize | neve | `B [2]` | 2h<br>2h | creel |
| T14 | **Make fabric cleanup --remote list origin-only weft branches and count squash-merged branches as landed** | [`cleanup-remote-weft-only`](design-cleanup-remote-weft-only.md) | darn · solid | Code-Burler-Fix | neve | `A [1]` | 3h<br>3h | fabric |
| T17 | **Weave verify halt says a verify fixer takes the failure after the fixer ladder is spent** | [`weaver-spent-ladder-stop-reason`](design-weaver-spent-ladder-stop-reason.md) | darn · light | Code-Burler-Fix | neve | `A [1]` | 2h<br>2h | weaver |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **Say when adopt leaves a self-driven beam without its orch**<br>• Making a self-driven beam from an orch session takes create, adopt and beam start, and no verb says the orch stays down | [`self-driven-beam-orch-down`](design-self-driven-beam-orch-down.md) | darn · light |  | 2 |  | 2h<br>2h | orch |

## Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T15 | **Format after the gate passes, and remove unused C# imports in the same place** | [`format-after-gate-csharp-imports`](design-format-after-gate-csharp-imports.md) | darn · light | T9<br>T1 |  |  | 3h<br>3h | gate, dotnet |
| T16 | **Keep the host wait from stalling every run under the remote-refs lock** | [`ls-remote-hang-holds-refs-lock`](design-ls-remote-hang-holds-refs-lock.md) | darn · solid | T3<br>T14 |  |  | 3h<br>2h | fabric, batten, git |

## Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | `draft` **Keep the farm machine copy of the Windows setup script current**<br>• The hand-copied lymfarm-setup.cmd on a farm machine goes stale after a build change, with nothing saying so | [`farm-setup-script-stale-copy`](design-farm-setup-script-stale-copy.md) | darn · light |  |  |  | 0m<br>0m | farm |

## Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  | 10d<br>1d | codex, shuttle |

## Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F2 |  | **PATTERN.local.md rendered by heddle beside PATTERN.md**<br>• Read PATTERN.md and a heddle-rendered, git-excluded PATTERN.local.md at the anchor, so a repository chooses committed or local rules | [`pattern-local-heddle`](design-pattern-local-heddle.md) |  | 2h<br>2h | pattern, heddle |
