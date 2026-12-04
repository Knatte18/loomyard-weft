```yaml
lens: fix-consistency
outcome: reported
```

Lens fix-consistency: checked that the fixer's changes agree with the sibling cards, criteria and cross-references around them.

**LOW** — card 8, File length bullet ("the `daemon` struct's comment on its intake episodes says `triageFailures` covers the triage step's reads, state writes and line")
- **Summary:** The fix rewords the `triageFailures` clause of that comment but leaves its twin stale. The same comment says `intakeReads` covers "reads of the level, beam.yaml and the bug notes". Card 8 moves the bug-note read out of the intake step into `runTriage`.
- **Evidence:** `internal/dobbyengine/loop.go:537-539`. Card 8 also says "`IntakeDeps` loses `Notes`" and "`daemon.intakeStep` keeps the intake alone".

The rest of the change set agrees with its surroundings:
- **Card 1's toggle and launch lines:** with the fallbacks dropped, `TestAutonomyToggle_StepsOffOnFullAndPrintsEachLevel` and `TestWithLaunchFacts` pin only the three levels. Nothing else in the plan refers to the dropped unknown-level branches.
- **Ratchet targets:** the only card members in `wiring.go`, `drive.go`, `dobbydeps.go` and `loop.go` belong to cards 4 and 8. Both now carry the ratchet target or the loop.go bound. The `Deps` matches in other cards are same-named types in other packages.
- **Card 9's wider scan:** card 1's `slices.Contains(beamsetting.AutonomyValues(), text)` stays allowed. So does card 5's check that the root value is one of `stopclass.Levels`. The `switch` sites the wider rule could reach (`beamcli/autonomytoggle.go`, `orchcli/paths.go:43`, `orchengine/prompt.go:73`) are all rewritten or deleted by card 1. No production composite-literal level list exists. The bound the PATTERN file now states matches card 5's deletion of `AutonomyFullText`.
- **Card 4's Slack help wording** "halts or full" matches what card 4 says `orchAutonomous` answers, which is what `On` answered.
- **Card 5's header wording** matches the chase row at `halts` and `full`.
- **Card 8's owed-flag rule** agrees with the line saying conclusions owe a line "whenever a conclusion leaves a fresh covered note" and with `triageLineGoes`' new clause. The new walk rows fit the harness's fake `Post`.

Tool calls made beyond my context:
1. grep of the other plan cards for twins of the changed text (scan, fallbacks, owed flag, hook, ratchet, tests). My context did not hold cards 0, 2, 3 and 7.
2. grep of card 2's comparisons and of production `switch` statements on level-named tags. This checked the wider scan against code the cards don't rewrite.
3. A map from members of the three ratcheted files and loop.go to the cards that edit them. This checked the ratchet's reach across every card.
4. grep for composite-literal level lists, and a read of `gateslot/keynames.go:50-60`. This checked for false positives under the wider scan.

No throwaway repositories created.
