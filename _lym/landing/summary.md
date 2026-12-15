# Hub view: shorter gate list, farm pairing and idle state, ask-only inbox

Four panels of the hub view showed things that were not so.
This change fixes each.

## Gate runs panel

The panel listed the tier runs of every live hub and kept every run that ended in the last 24 hours, with no cap.
It now lists the page's hub alone.
Ended runs stay for 2 hours (`gateRunsWindow`), at most 10 of them (`gateEndedCap`), failed and blocked ones first and newest first within each group.
The hub filter and the Hub column are gone, since the panel holds one hub.

## Farm panel

`gatecli.FarmMachinesOfHub` kept a machine only when its record named this exact hub path, so a paired machine looked unpaired on every other hub's page.
A record that did not read was dropped without a word, which also showed as unpaired.

- `gatecli.FarmMachines` replaces it and returns every farm machine of the user, each with `PairedWithHub` and a `RecordCause` when its record does not read.
- The panel lists every machine.
  One not paired with the page's hub shows the `lym gate farm pair --ssh ssh://<user>@<host>:<port>` command for it.
  A record that does not read shows its cause as an error, never as unpaired.
- The panel's switches and the farm state show only when some machine is paired with the hub.
  The throttle actions refuse a machine not paired with the hub (`checkMachine`).
- The text for a machine with no farm machine at all now says no farm machine is paired with this machine.

## Farm state: up, idle, down

The panel, the hub header and reed's status bar read the farm as down whenever the hub's listener held no connection.
The listener starts only at the hub's next `lym gate test`, so a hub that ran no gate lately showed down.
The farm now has three states:

- `idle`: no listener runs and the last one recorded no failed bind; the panel says the next `lym gate test` starts it.
- `down`: the listener runs and takes no run, the last listener failed to bind, or its state cannot be read.
- `up`: otherwise.

The header's farm square, which read "up" while the listener mirrored a queue, now shows the same state as the panel.
Reed's status bar shows `farm idle` where it showed `farm down` (`farmBarState` in `internal/gatecli/farmthrottle.go`).

## Inbox

An interactive session whose turn ended without output files is in `SessionAsking` with cause `SessionCauseAwaitingInput`.
Any such session idle at its prompt, such as one of the hub's prime, therefore counted as an ask in the inbox and in the operator count, with no run to link to and no form on its line.
`askingSessions` in `internal/viewcli/runs.go` now keeps only a session whose cause is `SessionCauseAsk`.
An asking item carries its strand and gets an `open pane` form, which runs `reed window .` in the session's worktree.
A session of the hub's prime has no slug, so the action finds its item by strand and runs in the prime.
`docs/hub-view.md` and the package doc are updated to match.

## Design decisions

- The ended-run cap counts failed and blocked runs inside the same 10, so a hub with many failures hides older passes, and the reverse.
- "Idle" needs both no live listener and no recorded bind failure, so a listener that died of a failed bind still reads down.
- `FarmMachines` returns machines whose record does not read instead of an error, so one bad record does not hide the others.

## To check by hand

The tests in the diff cover the machine list, the status bar text, the ended-run order and cap, and the asking filter; the rendered pages below are not covered.

- Open a hub's page whose machine is paired with other hubs only, and check the farm panel lists the machine with its pair command.
- On a hub with no running listener, check the header, the farm panel and reed's status bar all say `idle`, then start a gate and check they say `up`.
- With an interactive session idle at its prompt, check the inbox shows no item and the count is zero.
  With a session that asks a question, check `open pane` opens its pane.
- The ended-row test in `internal/hubview/gateruns_test.go` asserts tier, host and state for the failed row only; the passed rows of the cap are checked by name and order alone.
- `farmBarState` in `internal/gatecli/farmthrottle.go` duplicates the idle and down decision of `readFarmState` in `internal/hubview/farm.go`, and the two can drift; reed's bar `farm idle` text is new and has no consumer check beyond `TestFarmBarText`.

## Merge danger

The change also reaches `gatecli` (the `FarmMachines` API and reed's status bar text) and `viewcli` (the machine list and the asking filter that feeds the operator count).

**Door:** two-way
**Blast radius:** hubview
