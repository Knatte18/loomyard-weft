# Card 22 — orchcli-rules

**Create:**
- `internal/orchcli/choices.go`
- `internal/orchcli/choices_test.go`
- `plan:internal/orchcli#holdStepFacts` -> `type holdStepFacts struct`
- `plan:internal/orchcli#holdStep` -> `type holdStep int`
- `plan:internal/orchcli#ownHoldStep` -> `func ownHoldStep(f holdStepFacts) holdStep`
- `plan:internal/orchcli#remoteStrandFacts` -> `type remoteStrandFacts struct`
- `plan:internal/orchcli#remoteControlStrand` -> `func remoteControlStrand(f remoteStrandFacts) (string, bool)`
- `plan:internal/orchcli#noticeHubFacts` -> `type noticeHubFacts struct`
- `plan:internal/orchcli#noticeForHub` -> `func noticeForHub(f noticeHubFacts) bool`
- `plan:internal/orchcli#hubEntryFacts` -> `type hubEntryFacts struct`
- `plan:internal/orchcli#drivableEntry` -> `func drivableEntry(f hubEntryFacts) bool`
- `plan:internal/orchcli#TestOrchChoices` -> `func TestOrchChoices(t *testing.T)`

**Edit:**
- `internal/orchcli#ownHoldCovers`
- `internal/orchcli#orchCLI.launchRemoteControlName`
- `internal/orchcli#InstallPushNotifier`
- `internal/orchcli#reconcileNotifierFor`
- `internal/orchcli#drivableLocation`
- `internal/orchcli#TestStart_LaunchPassesAndMarksRemoteControl`

**Uses:**
- `internal/orchcli/doc.go`
- `internal/orchcli#UnderOwnHold`
- `internal/orchcli#refuseNonPrime`
- `internal/orchcli#beamUpRefusal`
- `internal/orchcli#runsWindowTitleOf`
- `internal/orchcli#StampAutonomy`
- `internal/orchcli#orchCLI.orchSpec`

**After:**
- `21-orchcli-rigs`

**Intent:**
Move `internal/orchcli`'s rules that a test reaches only through a real hub (D2) into pure functions in the new production file `internal/orchcli/choices.go`.

- Under-own-hold: `holdStepFacts` holds whether the subject is the root, whether a hold of this machine lists it, and whether its board entry records an owner of its own.
  `ownHoldStep` returns covered (listed), not covered (the root or an own owner, unlisted) or up (move to the subject above).
  `ownHoldCovers` keeps its reads in today's order, the early `false` with no hold of this machine before any subject is resolved, and the parent read on each up step; `UnderOwnHold` and its logging do not change.
- Remote-control strand name: `remoteStrandFacts` holds whether remote control is on and the orch's engine has it, whether the strand is listed, the listed name, and the fixed strand name or the error reading it.
  `remoteControlStrand` returns the strand whose session name is formed, or false for a launch without remote control: off, or no fixed name for an unlisted strand.
  `launchRemoteControlName` reads the fixed name only for an unlisted strand, as today, and keeps both warn logs and the name formation.
  `TestStart_LaunchPassesAndMarksRemoteControl` already tests this rule at `tier0`, so the function's rows join it (D2) as a subtable over `remoteStrandFacts`: remote control off, listed, unlisted with a fixed name, unlisted with none.
- Reconcile and push notifier choices: `noticeHubFacts` holds the hub's own path and the path a notice names, cleaned by the caller; `noticeForHub` reports whether the notice is the hub's.
  `InstallPushNotifier` compares hub paths and `reconcileNotifierFor` Bolt directories through it, each returning not posted for another one.
  `hubEntryFacts` holds an entry's name and whether it is a directory; `drivableEntry` reports whether `drivableLocation` resolves it as a candidate: a directory not opening with `.` or `_`.
- The other families D2 names hold no decision a real hub alone reaches, so no function moves for them and only their tests fold (D2's already-pure clause):
  the start refusal over the worktree's geometry is `refuseNonPrime` and `beamUpRefusal`, pure over the facts `readBeamFacts` reads, with `TestRefuseNonPrime` and `TestBeamUpRefusal` their `tier0` tables;
  the launch arguments are `orchCLI.orchSpec`, pure over the loaded config;
  the runs window title is `runsWindowTitleOf`, with `TestRunsWindowTitleOf`;
  the halt's autonomy carry is `StampAutonomy`, pure, over `hubgeom.Autonomy`'s lower-package answer, and with no `tier0` test today, so `TestOrchChoices` takes its rows;
  and the parent orch strand choice is `orchroute`'s walk (`parentOrchStrand` and `nearestLiveParent` pass their inputs on), a lower package's answer (D5).

`TestOrchChoices`, in the new `tier0` file `internal/orchcli/choices_test.go`, is one table per function with literal expectations: each hold step; the same and another hub; a directory, a dot and an underscore directory, a file; and `StampAutonomy` over a level, its line carrying the stamp separator and the level.
The hold rule's only test today, `TestUnderOwnHold`, is `tier1` over a real hub, so the table is new (the overview's reading of D2), and `TestUnderOwnHold` keeps one wiring row in card 25.
The table adds under 0.1 seconds to one `tier0` run.

Bound: no moved function waits, sleeps, locks, spawns or assigns a deps field; `internal/orchcli/dobbywatch.go`, the package's file `cmd/lym/daemonwakeups_test.go` lists, and `start.go`, its ratchet-listed file, are not changed.

**ImpactSummary:** Five production members of `internal/orchcli` call new pure functions, signatures and outcomes unchanged; `internal/beamcli`'s calls of `UnderOwnHold` see no change.
