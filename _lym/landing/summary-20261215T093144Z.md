# Hub view: fix gate list, farm pairing and state, and idle-session inbox

Four hub view panels misled the operator.
This change fixes each at its source.

## Gate runs panel

The panel read the gate of every live hub and kept every tier run that ended in the last 24 hours, with no cap.
It now reads only the page's hub (`gateRunsPanel.Render` passes `request.Hub` to `readHubGate`).
`gateRows` keeps the runs that ended within `gateRunsWindow`, now two hours.
Failed and blocked runs come first, newest first within each group, and at most `gateEndedCap` (ten) are listed.
The hub filter and the Hub column are gone, since the panel shows one hub.

## Farm panel: every farm machine

`gatecli.FarmMachinesOfHub` kept only the machines whose record lists the hub,
and it dropped a record that failed to read without a word.
So every hub but the ones named in the record said "No farm machine is paired with this hub".
It is replaced by `gatecli.FarmMachines`, which lists every farm machine under the state directory.
For each machine it says whether the machine is paired with the hub, and it gives the cause when the record does not read.
The panel lists them all:

- a machine paired with the hub shows its throttle, slots and holders, as before;
- a machine not paired with it shows the `lym gate farm pair --ssh ssh://<user>@<host>:<port>` command for that hub;
- a machine whose record does not read shows the cause.

The farm state and switches show only when at least one machine is paired with the hub.
The throttle action now refuses a machine that is not paired with the hub (`checkMachine`).
With no farm machine at all, the panel says no machine is paired with this machine.

## Farm state: idle versus down

`readFarmState` took `farmlisten.State.DownReason`'s no-live-listener reason as a down farm.
But the listener starts only when the hub next runs `lym gate test`, so a hub that had run no gate lately read as down.
It now returns one of three states:

- `idle`: no listener runs, and the last one recorded no failed bind;
- `down`: a listener runs and its farm takes no run, or the last listener's bind failed;
- `up` otherwise.

The panel says an idle listener starts at the next `lym gate test`.
The header shows the same three states instead of judging up by whether a queue was mirrored.

## Inbox: only sessions that ask

`judgeTurnEnd` gives an interactive session whose turn ended without output files the state `SessionAsking` with cause `SessionCauseAwaitingInput`.
`readAsking` counted every `SessionAsking` session, so an orch idle at its prompt stayed an inbox item, and in the count, for as long as it sat there.
The new `askingSessions` keeps only cause `SessionCauseAsk`.

An asking item now offers `open-pane`, an action-table entry that runs `lym reed window .` in the session's worktree.
That is the run's task worktree, or the hub's prime for a session of the prime.
A prime session has no slug, so the action finds its item by strand.
An asking item's flight key holds the strand (`InboxItem.key`), so two sessions of one run do not share a key.

## Design decisions

- The ended-run window and cap are two hours and ten runs, named constants in `gateruns.go`.
- The pair command a machine row shows is built from the machine directory's host and port.
  A host whose characters the directory name replaced, such as an IPv6 address, shows the replaced form.
- `open-pane` opens a desktop terminal window attached to the worktree's reed session, through the existing `lym reed window` verb.
  It does not focus a single pane.

## Tests

- `TestGateRows_ShowTheHubsRunsInFlightAndItsLatestEnded`: the cap, failed-first order and two-hour window over real run records.
  It also checks that the panel leaves out the runs of another hub on the page.
- `TestFarmMachines_ListsEveryMachineWithItsPairingOfTheHub` (gatecli): pairing per machine, and the cause of a record that does not read.
- `TestFarmPanel` (hubview): the pair command and record cause per machine, the idle state of a hub with no listener,
  and the two unpaired cases.
- `TestAskingSessions` (viewcli): a question asks and an idle prompt does not.
- The inbox and action tests cover the `open-pane` form and the prime session's action check.

## Merge danger

**Door:** two-way
**Blast radius:** hubview
