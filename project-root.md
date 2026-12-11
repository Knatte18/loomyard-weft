# P0 Root: entries under no project

Rendered 2026-12-11 15:49 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence _batch_ (default) · Triage types _bug_ (default) · PR setting **off** · Window _next_ (machine) · Max runs **9** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (7)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Reflect friction at hub level, after the run lands** | [`close-window-after-run-shed`](design-close-window-after-run-shed.md)<br>[Sketch](decision-close-window-after-run-shed.md) | raddle | Raddle-Write | neve | `A [1]` | 5h<br>3m | batten, loom |
| T11 | **Format every language automatically where a row ends**<br>• ruff format, gofmt, prettier/biome, dotnet format whitespace run by lym before the row gate; formatters only, green carry kept | [`language-format-lint`](design-language-format-lint.md) | darn · solid | landing · Finalize | neve | `A [1]` | 1h<br>1h | gate, loom |
| T12 | **Renew tented tokens ahead of expiry and show time left to re-login**<br>• renew an idle tented session token near expiresAt, outside the tent | [`tented-token-renew-ahead`](design-tented-token-renew-ahead.md) | darn · solid | Describe | neve | `A [1]` | 2h<br>58m | shuttle, claude, board |
| T15 | **Raddle files its tasks released, not as drafts**<br>• Approved raddle proposals put their tasks straight into the queue | [`raddle-files-released`](design-raddle-files-released.md) | darn · light | landing · Finalize | neve | `A [1]` | 41m<br>41m | loom, shed |
| T16 | **One table of what each autonomy level lets the orch decide**<br>• off, halts and full per kind of decision, in one place the orch prompt and board-policy point at | [`autonomy-levels-matrix`](design-autonomy-levels-matrix.md) | darn · solid | PR-Review | neve | `A [1]` | 3h<br>41m | orch, heddle, docs |
| T19 | **Judge farm-carried programs from provisioned toolchains** | [`farm-node-carrie-followup-8a4e8d`](design-farm-node-carrie-followup-8a4e8d.md) | darn · light | Describe | neve | `A [1]` | 1h<br>41m | farm, gate |
| T21 | **Carry the board's post-save render warning in write results** | [`board-raddle-wai-followup-38217f`](design-board-raddle-wai-followup-38217f.md) | darn · solid | Code-Burler-Fix | neve | `A [1]` | 1h<br>40m | board |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T22 | **Reach the farm over outbound SSH alone**<br>• Carry the farm-to-listener connection in an ssh -R forward, for callers that take no inbound connection | [`farm-over-ssh-only`](design-farm-over-ssh-only.md) | darn · solid | T19 |  |  | 51m<br>35m | farm, gate |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T18 | **Accept a cross-machine reply from the orch a message was forwarded to** | [`creel-cross-hub-followup-1d10bf`](design-creel-cross-hub-followup-1d10bf.md) | darn · light | T7 |  |  | 1h<br>41m | creel |

## Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | L | `parked` **Probe a Codex session web call before a Codex web hook**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11) | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 5d<br>3d | codex, claude |

## Enhancements (4)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E2 |  | **Drop a review escalation forward whose round is settled before the orch acts**<br>• circling accept refuses with not awaiting when the round was accepted first | [`escalation-forward-settled`](design-escalation-forward-settled.md) |  |  | 29m<br>29m | loom, dobby |
| E3 |  | **Decide whether accepting over a BLOCKING finding stays held at full** | [`autonomy-levels-followup-952e81`](design-autonomy-levels-followup-952e81.md) |  |  | 12m<br>12m | orch |
| E4 |  | **Release raddle-filed parts once their park lifts** | [`raddle-files-rel-followup-772b50`](design-raddle-files-rel-followup-772b50.md) |  |  | 10m<br>10m | board, loom, shed |
| E5 |  | **Verify claude auth status renews a token 15 minutes before expiry** | [`tented-token-ren-followup-53dc8a`](design-tented-token-ren-followup-53dc8a.md) | T12 |  | 6m<br>1m | shuttle, claude |

## Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T20 | **Declared card dependencies in the plan format** | [`dag-batcher-run-followup-963d71`](design-dag-batcher-run-followup-963d71.md) |  | 2h<br>2h | webster |
