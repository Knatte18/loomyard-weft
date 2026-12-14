```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. For each function and branch the diff adds or changes, I ran one concrete case through it.

**Function / branch, case run, verdict**

- `viewcli.readRuns`, board read fails: it returns `read the board: …`, and the hubs panel shows it as `RunsCause`. Correct.
- `viewcli.readRuns`, one run's `listing.Read` fails: that run is left out with a warning and the others still show. Correct as documented, but the warning repeats on every 5-second refresh of each panel.
- `viewcli.readRuns`, run Cancelled with its pair kept, child still at PR-Review, PR record not ended: an A5 item is built and counted. **Wrong** (F2).
- `viewcli.readRuns`, run Cancelled while its child was `running` and the marker holds `driver-dead|running|…`: `LiveNotices` matches the child's state and an A4 item shows indefinitely. **Wrong** (F2).
- `viewcli.readRuns`, child absent (pair not here, nothing on origin): `records.Child.State` is "" and no marker key has an empty state, so there are no notices. Correct.
- `viewcli.readHalt`, autonomy read fails: `AutonomyQuietly` reads `AutonomyOff`, a valid level, so `Settle` does not panic (`hubgeom/autonomy.go:102-113`). Correct.
- `viewcli.readHalt`, precondition-unmet halt that left no history entry: the facts are read from an older entry. **Wrong** (F4).
- `viewcli.readPullRequest`, child at PR-Review with `Continue: true`: nil. With no record: nil. Read error: warning and nil. Correct.
- `viewcli.readAsks`, live record missing but a tracked copy present: the record is seeded, so a write happens. Out of this lens; the handler owns side effects.
- `viewcli.readAsking`, shuttle config fails to load: warning and nil. `shuttleengines.New` only builds constructors and runs nothing. Correct.
- `viewcli.pairOf`, worktree absent: nil. Correct.
- `hubview.haltKind`, empty class: read as `ClassUnnamed`. With `HaltsAtRow` 3 at `halts` it is operator; with 0 at `full` it is held. Correct by the table.
- `hubview.haltKind`, a class the table lacks (written by another lym build): `stopclass.Settle` panics. **Wrong** (F1).
- `hubview.haltKind`, awaiting-by-design stop whose class is "" and whose facts are empty: filed as "Halts others settle", with a chase time. **Wrong** (F5).
- `hubview.haltKind`, `lymSettles` fixed at 0: the operator verdict does not depend on it (`stopclass.go:176-180`). Correct.
- `hubview.InboxItems`, no runs: nil. Mixed kinds: grouped by kind, then by `Since`. Correct.
- `hubview.InboxItems`, a run with two live notices: both get the marker's mtime as `Since`, so their ages and "oldest first" order are wrong. **Wrong** (F6, LOW).
- `hubview.OperatorCount`: counts every kind except held halts. Correct.
- `hubview.inboxPanel.Render`, `ReadRuns` error: the cause shows above "Nothing waits.". Unknown kind filter: "Nothing waits.". Width 4 / height 2: compact. Correct.
- `hubview.inboxPanel.Render`, ask past its deadline (`left` < 0): shows `due in -2m0s`. **Wrong** (F7, LOW).
- `hubview.readHubBlock`: hub with a `Cause` returns an empty block. `ReadRuns` nil reads as no runs, so `inbox 0`. `ReadRuns` error gives `RunsCause`. Correct.
- `hubview.Hub.runs`, nil reader: nil, nil. Correct.
- `hubview.readHubGate`, pool read fails: the error is joined and the other parts still show. Correct.
- `hubview.readFarmQueue`, listener not held: nil. Held but `Queue` nil: nil. `Farms` empty: Host "". Correct.
- `hubview.gateRows`, holder with an empty tier: skipped. Holder whose worktree is the hub path itself: `worktreeRoot` returns (path, false) and the name is the hub's base name. Acceptable.
- `hubview.gateRows`, waiter with no worktree (older binary): named `pid N`, never de-duplicated. Correct per D6.
- `hubview.gateRows`, local waiter plus a queued farm entry for the same root and tier (farm entries use `tierName`, `gatecli/farmattempt.go:363`, the same `tierN` key): shown once, as the farm's. Correct.
- `hubview.gateRows`, ended records: a record with a zero `End` is dropped by the window. A carried or build record is dropped. A record with `BlockedBy` set shows as blocked. Correct.
- `hubview.gateRows`, `machinename.Name` fails: `localHost` is "" and the cause is shown. Correct.
- `hubview.runProgress`, elapsed past expected: full bar with the overrun. Expected 0: elapsed alone. Elapsed negative because a farm's `Since` is ahead of this clock: `Fill` goes negative. **Wrong** (F8, LOW).
- `hubview.worktreeRoot`: a path under the hub gives (hub/first, true); a path outside gives (path, false). Correct.
- `hubview.gateRowMatches`: "ended" keeps only ended rows, "running" only running in-flight rows, and the hub filter applies. Correct.
- `gateslot.RecentRunHistory` / `RunHistory.Expected`, `RunRecord.TierKey`: same as the chooser. Correct.
- `gateslot.waiterOf`: copies `Worktree`. Correct.
- `dobbyengine.LiveNotices`: absent marker gives nil. A key with a different state is dropped. A malformed key is dropped. Correct apart from F6.
- `landingshed.ReadPullRequestFacts`: no record gives (zero, false, nil); `AwaitsWord` is `!Continue && !ReviewEnded`. Correct.

**Findings**

**F1. MEDIUM, design. A halt class the table lacks panics the hubs and inbox panels.**
- Location: `internal/hubview/inbox.go` `haltKind` (diff 006, line 835).
- Path: `haltKind` passes `halt.Class`, read from the child's history-entry facts (`viewcli/runs.go` `readHalt`: `stopclass.Class(newest.Class)`), straight to `stopclass.Settle`.
- `Settle` panics on a class outside its table (`internal/stopclass/stopclass.go:167-171`).
- `lym view serve` runs for a long time. When a newer or older lym build's driver writes a class this server's table lacks, every hubs and inbox panel request for that hub panics. Every hub's block is affected, because the hubs panel reads every hub.
- The fix: treat an unknown class as `ClassUnnamed`, or as held, before calling `Settle`.

**F2. MEDIUM, design. Runs that already ended still give inbox items and are counted.**
- Location: `internal/viewcli/runs.go` `readRuns` (diff 011, lines 264-274), and `internal/hubview/inbox.go` `InboxItems`.
- Every batten run gets notices, asks, a pull request and asking sessions, whatever its state; neither function checks `InFlight`. Only the halt is tied to `runfsm.Halted`.
- The dobby stops watching a done or cancelled run (`internal/dobbyengine/passes.go:142`), so nothing drops its marker keys afterwards.
- So a run cancelled while its child was `running`, after a `driver-dead` notice, keeps an A4 item for as long as its records stand.
- A run cancelled at PR-Review with its pair kept keeps an A5 item.
- Both count in `OperatorCount`, so the hubs panel's red inbox badge stays on for runs nobody can act on.
- The research doc's A4 is "for live runs".

**F3. Not filed:** the gate-runs host and tier joins checked out correctly.

**F4. LOW, design. A precondition-unmet halt shows an earlier halt's class and count.**
- Location: `internal/viewcli/runs.go` `readHalt` (diff 011, lines 293-302).
- It always takes the child's newest history entry as the halt's.
- The driver says a precondition-unmet halt appends no entry, "so the newest entry of such a stop belongs to an earlier verdict" (`internal/sheddriver/stopidentity.go:70-80`).
- The view then shows that earlier entry's class, `halts_at_row` and stuck cause as this halt's.
- It can also file the halt as A1 or A2 by the old class.

**F5. LOW, design. A wait by design is listed as a halt another settler holds.**
- Location: `internal/hubview/inbox.go` `haltKind`.
- The driver gives an awaiting stop outside the table an empty class (`stopidentity.go:63-64`) and records no facts for it.
- The view reads "" as `ClassUnnamed` with `HaltsAtRow` 0, so the stop lands under "Halts others settle", with "chased after …".
- Nothing settles or chases such a wait, so the A2 line misstates who holds it.

**F6. LOW, design. Every live notice of a run shows one age.**
- Location: `internal/dobbyengine/runnotice.go` `LiveNotices` (diff 004, lines 39-51).
- `Since` is the marker file's mtime for every key. Each new notice or episode prune rewrites the file, which resets the age of every older live notice.
- So A4 ages and the inbox's "oldest first" order are wrong when a run has two notices, or one that outlived a rewrite.
- The key's third field holds the episode stamp, but it is not used.

**F7. LOW, design. An overdue ask shows a negative time left.**
- Location: `internal/hubview/inbox.go` `Render` (diff 006, lines 919-921).
- When an open ask's deadline has passed but its state has not yet turned timeout, `left` is negative.
- The line then reads `due in -2m0s`. It is red, but the wording is wrong.

**F8. LOW, design. A farm clock ahead of this one gives a negative progress bar.**
- Location: `internal/hubview/gateruns.go` `runProgress` (diff 006, lines 349-358).
- `entry.Since` comes from the farm machine's clock. When it is ahead of this one, `elapsed` is negative.
- `Fill` becomes a negative `int`, which renders an SVG `width="-3"`, and the text reads `-3s / 4m0s`.

**Tool calls**

1. `hubgeom/autonomy.go` lines 81-130, `shuttleengines.New`, the farm `Tier` field in `gatecli/farmattempt.go`, and removals in `runnotice.go`. My context lacked whether the autonomy level is validated (so whether `Settle` can panic on a level), whether building the engine set starts anything, how farm entries name their tier, and whether the notice marker is ever cleared.
2. Writers of `StateCancelled`, and the marker's cleanup and file name. My context lacked what a cancel writes and whether the dobby still watches a cancelled run.

I created no throwaway repositories.
