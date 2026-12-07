# P0 Root: entries under no project

Rendered 2026-12-07 13:03 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence _batch_ (default) · Triage types _bug_ (default) · PR setting **off** · Window _next_ (machine) · Max runs **4** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T18 | **The board README leads a parked entry's title with a parked tag**<br>• Show parked as a code span before the title, as draft is shown | [`readme-parked-tag`](design-readme-parked-tag.md) | darn · speed | landing · Finalize | neve | `B [2]` | 54m<br>54m | board |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **A stop the arbiter holds still reaches the orch**<br>• Hold run-watch and autonomy mail for a stop while its arbiter holds it | [`arbiter-held-stop-notice`](design-arbiter-held-stop-notice.md) | darn · light |  | 2 |  | 21m<br>21m | arbiter, dobby, orch |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Probe a Codex session web call before a Codex web hook**<br>• **Parked**: Operator hold (2026-12-07): Codex is disabled | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) | darn · light | T9 |  |  | 1d<br>2h | codex, claude |

## Bugs (3)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| B1 |  | **An agent cannot turn on Remote Control without a click at the machine**<br>• Let an agent or orch ask lym to inject the named remote-control command for a strand | [`agent-rc-on`](design-agent-rc-on.md) |  | 32m<br>32m | orch, creel, reed |
| B2 |  | **loom: waiting on a long gate run counts against the seat's session time limit and halts the run** | [`gate-wait-session-limit`](design-gate-wait-session-limit.md) |  | 3m<br>3m | shed, gate, loom |
| B3 |  | **gate test: a poll after a tracked-file edit silently abandons the running call and starts over** | [`gate-poll-tree-change-restart`](design-gate-poll-tree-change-restart.md) |  | 3m<br>3m | gate |

## Enhancements (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E2 |  | **Pair the gate farm once per host machine, not per hub**<br>• One SSH pairing per machine; a new hub reuses it and sets up its own token and listener over SSH | [`farm-pair-per-host`](design-farm-pair-per-host.md) |  | 5h<br>5h | farm, gate |
| E4 |  | **Design round for the closed area: nine questions from the outside-needs survey**<br>• **Parked**: Operator hold (2026-12-07): waits for the operator's design round<br>• Operator answers wait; orch recommendations per question | [`area-design-round`](design-area-design-round.md) |  | 24m<br>24m | process, reed, claude |
