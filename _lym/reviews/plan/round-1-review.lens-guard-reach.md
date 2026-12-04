```yaml
lens: guard-reach
outcome: reported
```

guard-reach lens: whether each guard, refusal or branch the cards add can be reached, and whether the site it guards recurs unguarded elsewhere.

**Per guard, reachable or not**

- **Card 1, `checkTaskSetting`'s refusal of a YAML boolean or a renamed text for beam.autonomy:** reachable. A worktree or local layer holding `autonomy: true`, or a `run_settings` holding a JSON bool, reaches it through `LookupWithSource`, `CheckLocalValues` and `setSparse`'s `validateOverride`.
- **Card 1, `nextAutonomy`'s "a level outside them steps to off":** not reachable. Its only input is `hubgeom.Autonomy` (`autonomytoggle.go:156`). That reader answers either a level `LookupAutonomy` has checked or `AutonomyOff` (`hubgeom/autonomy.go:94-109`), and after card 1 only the three names pass that check.
- **Card 1, `WithLaunchFacts`' "a level the map lacks reads the off line":** not reachable. `Paths.Autonomy` is `hubgeom.Autonomy` passed straight through, and a nil seam reads off.
- **Card 1, `ReadState` leaving an unknown stamp as it is:** reachable through any stamp outside the alias set in a state record.
- **Card 3, `Decide`'s panic on an action or level outside the constants:** reachable only through a caller's bug. Every production level source checked answers one of the three levels: `hubgeom.Autonomy`/`AutonomyWithRefusal` answer off on failure, `Readers.AutonomyLevel` answers off when nil, `goDriver.level` answers off, and `intakeStep` answers off on a failed read. The shedarbiter budget tests always set a level before `RuleBudget` runs (`call_test.go:324-329`); the unset case at :469 is no budget escalation.
- **Card 4, `RuleBudget` closed where `Decide(ActionBudgetAccept…)` is not `lym`:** reachable. A budget escalation at off or full gets there once the earlier closed cases have passed.
- **Card 4, circling accept refused at `held` (full):** reachable. An accept on an escalation whose facts hold an open BLOCKING finding, a red gate or an unread input gets there past `settlerRefusal` (`circling.go:155-166`, `fullAutonomyAcceptHold` at :280).
- **Card 4, the same refusal at an unread level:** reachable. `AutonomyWithRefusal` answers `read=false` on a failed chain or lookup (`hubgeom/autonomy.go:80-104`), and today's `preRun` already maps that case to full (`circling.go:390-396`).
- **Card 4, the Finalize accept refused at `held` or unread:** reachable, by the same path as today (`circling.go:230`).
- **Card 4, the Bouncer `FullAutonomy` seam:** reachable, with the same answer as today (`wiring.go:972-977`).
- **Card 4, the driver's `AwaitsOperator` at `held` or unread:** reachable once `Deps.Autonomy` answers `read=false` (`drive.go:1068`).
- **Card 4, `ApplyAutonomy` in both engines, `autonomySettingLookup`, pawl and Slack:** reachable at each level. The input is `hubgeom.Autonomy`, which is always a level.
- **Card 5, severe chase, severe post and intake rows:** reachable. In the Slack-reach watch, `mayBeOn` has `err != nil ||` ahead of the level check, so `Decide` is only asked once the read succeeded (`severe.go:280`).
- **Card 5, `intakeText`'s "root value that is no level shows the manual row":** reachable. The empty value of a view rendered with no beam modes gets there, and `root.Unread` is handled before it (`beammodes.go:356-359`).
- **Card 6, `checkTaskSetting`'s refusals for the four triage keys:** reachable through a layer value or a `run_settings` value, a JSON number with a fraction included.
- **Card 8, `Post` failing while `OrchLive(worktree)` is false:** reachable when the orch is stopped but its state still records a strand. `NotifyOrchAt` checks only the recorded strand (`orchcli/notify.go:126`). The intake's own `Post` still walks to the nearest orch, which D7 allows.
- **Card 8, a nil `Triage.Notes` running no triage:** reachable in tests. `hubDobbyDepsStarting` wires it for every dobby.
- **Card 8, the owed-line condition ("an intake conclusion owes a line"):** reachable, but the state it guards no longer clears. See F1.
- **Card 9's scan, as the guard over "no Go branch compares a level":** reachable for the forms it names, but the guarded site recurs in forms it admits or misses. See F2.

**Findings**

- **F1, MEDIUM, class design. Location: `_lym/plan/08-beam-triage.md`, Intent "Memory and when a line goes".**
  The card makes the owed flag stay until a line posts, and sets it on every intake conclusion at every level. A conclusion that leaves no fresh covered note therefore keeps `LineOwed` set indefinitely. The next fresh `batch` note then fires `triageLineGoes` on the very next tick, skipping its `triage_batch_min`.
  D8 owes a line only while "an intake conclusion owes a line and a fresh note stands". Today's `postTriage` drops an owed line that has no fresh note: "An owed line with no unseen note to list is owed no more" (`internal/dobbyengine/triage.go`, `postTriage`, the `if memory.LineOwed { … LineOwed = false }` branch).
  Fix: keep today's drop of an owed line with no fresh note, so the flag outlives a tick only while a fresh covered note stands and its post failed.
- **F2, MEDIUM, class design. Location: `_lym/plan/09-autonomy-table-pattern.md`, Intent, the scan's match rule.**
  The scan fails only on `==`, `!=` or a `switch` case naming one of the nine level constants, and it admits maps keyed by level and `slices.Contains` over levels. So a Go branch can still decide by level, unseen by the scan, through:
  - a package's own constant or a literal, as today's `root.Value == AutonomyFullText` (`internal/boardengine/beammodes.go:190,358`) or `string(level) == "full"`;
  - a comparison of two level values, such as `last.Level != reading.Level`;
  - a `map[Level]bool` lookup;
  - `slices.Contains([]stopclass.Level{stopclass.LevelHalts, stopclass.LevelFull}, level)`.

  The scan therefore does not enforce PATTERN-autonomy-table's "Go branches ask it" for the forms the focus names.
  Fix: also flag a comparison whose operand has type `stopclass.Level`, `dobbyengine.AutonomyLevel` or a string that holds a level, plus `slices.Contains` or `slices.Index` over a level list other than `stopclass.Levels()`. Allow a map keyed by level only where its value is a string.
- **F3, LOW, class design. Location: `_lym/plan/01-autonomy-level-names.md`, Intent, the toggle and `orchengine` bullets.**
  "a level outside them stepping to off" (`nextAutonomy`) and "a level the map lacks reads the off line" (`WithLaunchFacts`) handle a state no caller produces. Both inputs come from `hubgeom.Autonomy`, which answers only a level `LookupAutonomy` checked or `AutonomyOff` (`internal/hubgeom/autonomy.go:94-109`; `internal/orchcli/paths.go:35`; `internal/beamcli/autonomytoggle.go:156`).
  Fix: drop both fallbacks, or index `stopclass.Levels` and let an unknown level fail loudly.

No throwaway repository was created.

Tool calls:
1. `internal/hubgeom/autonomy.go:40-112`, the severe `Level` seam and `fullAutonomyAcceptHold`: what a failed autonomy read answers and what the accept hold checks, which the manifest did not show.
2. `internal/shedarbiter/budget.go`, `internal/arbiterstop/arbiterstop.go` and `internal/shedarbiter/prompt.go`: the source of the level `RuleBudget` receives, to see whether `Decide` can be handed a level outside the constants.
3. Grep of `budgetPromptFacts` callers and the `Autonomy` fields in shedarbiter and arbiterstop: where `stop.Autonomy` comes from, one hop beyond the manifest.
4. Grep of the shedarbiter and arbiterstop tests for autonomy: whether a test fixture passes an empty level into `RuleBudget`.
5. Grep of `call_test.go`'s fixture level default and its budget cases: confirms that no budget path runs with an unset level.
