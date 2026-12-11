# P0 Root: entries under no project

Rendered 2026-12-11 15:34 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence _batch_ (default) · Triage types _bug_ (default) · PR setting **off** · Window _next_ (machine) · Max runs **9** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (7)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T11 | **Format every language automatically where a row ends**<br>• ruff format, gofmt, prettier/biome, dotnet format whitespace run by lym before the row gate; formatters only, green carry kept | [`language-format-lint`](design-language-format-lint.md) | darn · solid | Code-Burler-Review | neve | `A [1]` | 59m<br>45m | gate, loom |
| T12 | **Renew tented tokens ahead of expiry and show time left to re-login**<br>• renew an idle tented session token near expiresAt, outside the tent | [`tented-token-renew-ahead`](design-tented-token-renew-ahead.md) | darn · solid | Code-Burler-Fix | neve | `A [1]` | 2h<br>43m | shuttle, claude, board |
| T15 | **Raddle files its tasks released, not as drafts**<br>• Approved raddle proposals put their tasks straight into the queue | [`raddle-files-released`](design-raddle-files-released.md) | darn · light | Code-Burler-Fix | neve | `B [2]` | 26m<br>26m | loom, shed |
| T16 | **One table of what each autonomy level lets the orch decide**<br>• off, halts and full per kind of decision, in one place the orch prompt and board-policy point at | [`autonomy-levels-matrix`](design-autonomy-levels-matrix.md) | darn · solid | Code-Burler-Fix | neve | `A [1]` | 3h<br>26m | orch, heddle, docs |
| T17 | **Reflect friction at hub level, after the run lands** | [`close-window-after-run-shed`](design-close-window-after-run-shed.md) | motif | Discussion-Burler-Fix | neve | `A [1]` | 5h<br>25m | batten, loom |
| T19 | **Judge farm-carried programs from provisioned toolchains** | [`farm-node-carrie-followup-8a4e8d`](design-farm-node-carrie-followup-8a4e8d.md) | darn · light | Darn-Write | neve | `A [1]` | 1h<br>25m | farm, gate |
| T20 | **Declared card dependencies in the plan format** | [`dag-batcher-run-followup-963d71`](design-dag-batcher-run-followup-963d71.md) | darn · solid | Describe | neve | `A [1]` | 1h<br>1h | webster |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T21 | **Carry the board's post-save render warning in write results** | [`board-raddle-wai-followup-38217f`](design-board-raddle-wai-followup-38217f.md) | darn · solid |  | 1 |  | 1h<br>25m | board |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T22 | **Reach the farm over outbound SSH alone**<br>• Carry the farm-to-listener connection in an ssh -R forward, for callers that take no inbound connection | [`farm-over-ssh-only`](design-farm-over-ssh-only.md) | darn · solid | T19 |  |  | 35m<br>19m | farm, gate |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T18 | **Accept a cross-machine reply from the orch a message was forwarded to** | [`creel-cross-hub-followup-1d10bf`](design-creel-cross-hub-followup-1d10bf.md) | darn · light | T7 |  |  | 53m<br>25m | creel |

## Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | L | `parked` **Probe a Codex session web call before a Codex web hook**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11) | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 5d<br>3d | codex, claude |

## Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E2 |  | **Drop a review escalation forward whose round is settled before the orch acts**<br>• circling accept refuses with not awaiting when the round was accepted first | [`escalation-forward-settled`](design-escalation-forward-settled.md) |  | 14m<br>14m | loom, dobby |
