# Place task windows from the parent orch's window, in the background

A task window with no home now counts from the desktop of its parent orch's window, never from the active desktop.
The parent orch is the hub's orch for a root task and a beam's orch for that beam's tasks.
Under `next`, a root task of a hub whose orch window sits on B3 lands on B4; under `same`, on B3; under either, on a later desktop when that one is full.
A window that the placement opens no longer takes the focus.

## What was wrong

The placement found the parent's desktop through the parent's entry in the hub's places file.
The prime's window never has an entry there, so every root task's window waited out the parent wait.
It then fell through a chain of stand-ins: the parent's window found by its title, the parent's home, the first hub home.
A shell that retitles the orch window (`loomyard : tmux: client`) defeated the title lookup.
With no window of the hub open on its home, as in the logged run, the chain ended on the active desktop.

## What changed

- **Anchor from the process tree** (`internal/kwinplace/planner.go`, `OrchDesktop`).
  tmux lists the clients attached to the parent orch's reed session (`reedengine.Engine.ClientPIDs`, new).
  From each client the walk goes up the parent processes to the nearest one KWin reports a window of: the Konsole that shows the session.
  That window's desktop is the anchor, read at placement time.
  It is found whether lym or the operator opened it, and whatever its title says.
  `reedcli`'s `placementRequest` hands the flow this listing as `Request.ParentClients`.
- **No fallback to the active desktop.**
  When no client is attached, the listing fails, or KWin shows no window up any client's chain, the window stays where it opens.
  The plan log names the reason, and the window takes no home there (`ReportUpdate.Unanchored`, formerly `Fallback`).
  A window on several desktops or on all decides nothing.
  The parent wait (`parentwait.go`), the pre-launch parent wait, `Anchor`, `StandInAnchor`, the title lookup and `firstHubHome` are removed.
  So are the request fields they needed (`ParentTitle`, `PrimeWorktree`, `ModeOf`).
  `Plan` now refuses an anchor that is no desktop instead of taking the current one.
  The prime's own window has no parent and still counts from the current desktop.
  `parentwait.go` also leaves the list of declared unbounded waits in `cmd/lym/daemonwakeups_test.go` and `pattern/PATTERN-daemon-wakeups.md`.
- **Background open** (`internal/kwinplace/arm.js`, `ArmDesktop`).
  The arm script is now loaded for every placed window: under `off`, with no anchor found, or with a target on the current desktop.
  Without a planned desktop it moves the window nowhere.
  It records the window that holds the focus and follows later focus changes.
  A Konsole window not open when the script loaded never becomes that holder, even one KWin activates before reporting it added.
  Should KWin activate the claimed window, the script hands the focus back.
  It unloads itself once that happens, or once a 200 ms guard runs out.
  Without `QTimer` in the scripting engine it unloads at once after the claim-time check.
- **Mode source in the log.**
  An inherited mode is now logged as `desktop.window_placement of this hub on this machine`.

## Why the tenter hub's window read `off`

The desktop module's machine layer is a file in each hub's own Bolt checkout (`<Bolt>/.lym/config/desktop.machine.yaml`), not a machine-wide setting.
The ly hub's `next` lives in ly's file.
The tenter hub has no such file, and its prime's `beam.yaml` sets no `beam.window_placement`.
`same` is set nowhere for tenter, so the template's `off` applied, as the log said.
No code change makes tenter `same`; the operator sets it from tenter's prime with `lym config desktop --layer machine --set window_placement=same`.
The log wording above stops "on this machine" from reading as machine-wide.

## Tests

- `TestFlow_PlaceCountsFromTheParentOrchWindow` places a root task's window with the orch window on one desktop while the operator views another.
  Under `next` it lands on the desktop after the orch's, and under `same` on the orch's.
  A failed client listing and an orch window KWin does not show each leave the window where it opened.
- `TestOrchDesktop` pins the process walk: no client, no window up the chain, an unknown parent, and a terminal on several desktops or on all.
- `TestFlow_ArmDesktop` pins that the script is armed under `off`, with no orch window found, and for a target on the current desktop.
- `TestAttach_RealTmux` pins `ClientPIDs` against a real tmux client: none before attach, the client's pid after, none once the session is gone.
- `TestRecordings_PlaceCountsFromTheRetitledOrchWindow` replays a recorded desktop state in which the orch window is retitled.
  The window now reaches B3 through that window's process.

## To check by hand

- The arm script's focus hand-back runs only inside KWin, and no test drives it.
  Start a task while typing in another window and confirm the focus stays there and the new window opens on its target desktop.
- Set tenter's mode with the command above, then start a tenter root task and confirm it lands on the orch window's desktop.

## Merge danger

**Door:** two-way
**Blast radius:** desktop

A wrong change breaks window placement, which spans `kwinplace`, `reedcli`, `areacli` and the new `reedengine.Engine.ClientPIDs`.
