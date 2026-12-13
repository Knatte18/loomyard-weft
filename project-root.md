# P0 Root: entries under no project

Rendered 2026-12-13 13:05 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence _batch_ (default) · Triage types _bug_ (default) · PR setting **off** · Window _next_ (machine) · Max runs **9** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Prove the kwinplace session-bus back channel live** | [`kwinplace-no-use-followup-7ae50c`](design-kwinplace-no-use-followup-7ae50c.md) | darn · driver | Darn-Write | neve | `A [1]` | 1d<br>1d | reed |
| T9 | **A queued session command is resent and runs twice**<br>• Shuttle reads a /compact queued behind a running turn as taken for a prompt, and creel resends it | [`queued-compact-resent`](design-queued-compact-resent.md) | darn · light | halted · Code-Bouncer | neve | `B [2]` | 21m<br>20m | shuttle, creel, claude |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Expire the records store's archive tags on origin past a hub-wide retention, daily from the prime dobby** | [`archive-tag-origin-expiry`](design-archive-tag-origin-expiry.md)<br>[Sketch](decision-archive-tag-origin-expiry.md) | darn · solid |  | 1 |  | 0m<br>0m | fabric, git, dobby, report, pattern |

## Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | L | `parked` **Probe a Codex session web call before a Codex web hook**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11) | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 7d<br>5d | codex, claude |

## Bugs (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **Capture the goroutine stacks of a stalled pusher before the takeover ends it** | [`pusher-stall-stack-capture`](design-pusher-stall-stack-capture.md) |  | 51m<br>5m | board, fabric |

## Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E3 |  | **Weigh lym report's loss of folded board history before turning on fabric.bolt_squash** | [`bolt-squash-dail-followup-fedcc1`](design-bolt-squash-dail-followup-fedcc1.md) |  | 1h<br>1h | fabric, docs |

## Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T1 | **Expire the archive/ tags of weft on origin** | [`weft-archive-tag-expiry`](design-weft-archive-tag-expiry.md)<br>[Sketch](decision-weft-archive-tag-expiry.md) |  | 1d<br>5m | fabric, pattern |
