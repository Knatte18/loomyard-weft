# P0 Root: entries under no project

Rendered 2026-12-13 11:44 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence _batch_ (default) · Triage types _bug_ (default) · PR setting **off** · Window _next_ (machine) · Max runs **9** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (3)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Prove the kwinplace session-bus back channel live** | [`kwinplace-no-use-followup-7ae50c`](design-kwinplace-no-use-followup-7ae50c.md) | darn · driver | Darn-Write | neve | `A [1]` | 1d<br>1d | reed |
| T7 | **Fold the board branch's history daily from the prime dobby, verified and pushed leased** | [`bolt-squash-daily`](design-bolt-squash-daily.md)<br>[Sketch](decision-bolt-squash-daily.md) | arras · solid | landing · Finalize | neve | `A [1]` | 1d<br>1d | fabric, git, dobby, pattern, docs |
| T11 | **A long-lived pusher keeps its lock but stops pushing after the machine wakes** | [`pusher-hangs-after-wake`](design-pusher-hangs-after-wake.md) | darn · solid | Darn-Write | neve | `A [1]` | 1m<br>1m | landing, fabric, board |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **Getting started omits the plugin install and two setup refusals**<br>• update-plugins.sh only refreshes installed plugins and also refuses a HEAD not on origin/main; a non-empty records repository needs --force-bootstrap | [`getting-started-setup-gaps`](design-getting-started-setup-gaps.md) | darn · docs |  | 1 |  | 11m<br>6m | docs |

## Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **The piecer writes a verdict its reader cannot parse as YAML** | [`piecer-verdict-yaml-unread`](design-piecer-verdict-yaml-unread.md) | darn · solid | T9<br>T7 |  |  | 1d<br>1d | dobby, batten |
| T4 | **Expire the archive/ tags of weft on origin** | [`weft-archive-tag-expiry`](design-weft-archive-tag-expiry.md) | motif · light | T9<br>T7 |  |  | 1d<br>21m | fabric, pattern |

## Research (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | L | `parked` **Probe a Codex session web call before a Codex web hook**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11) | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 7d<br>5d | codex, claude |

## Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E3 |  | **Weigh lym report's loss of folded board history before turning on fabric.bolt_squash** | [`bolt-squash-dail-followup-fedcc1`](design-bolt-squash-dail-followup-fedcc1.md) |  | 13m<br>13m | fabric, docs |

## Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T5 | **Bring the README up to the tool as it stands** | [`readme-current`](design-readme-current.md) |  | 17m<br>17m | docs |
