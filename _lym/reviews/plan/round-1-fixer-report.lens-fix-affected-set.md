```yaml
lens: fix-affected-set
outcome: reported
```

Lens: fix-affected-set. For each finding whose premise is a set, I re-ran that finding's search and checked that the fix covers every member.

Findings left unchecked: F3, F4, F6, F9, F10, F11. None of them rests on a set of sites.

- **F1, ratcheted files the cards grow:** covered. I compared the full `fileLengthRatchet` list with every card's Edit sites. Beyond `verbs.go`, `fold.go` and `dobbydeps.go`, card 6 touches one more listed file: `internal/loomcli/wiring.go`, at 1668 lines. Its only change there is a `run` argument added inside the existing call at `internal/loomcli/wiring.go:719`, so the file gains no lines. Card 6's other orchcli sites are in `notify.go`, which is not listed.
- **F2, every `Deps.Notice` caller:** covered. The new notice definition in card 7 names any line posted through `Deps.Notice`, which reaches every caller. That includes tidy, parked, loop and starts, which the review did not name.
- **F5, the comments that say a program-held question is left out:** covered. Only the comments at `verbs.go:1055` and `verbs.go:1088` say that. The comments at `chase.go:55` and `doc.go:321` say a program-held message is never chased. That stays true, because `isChaseable` is unchanged.
- **F8, the untagged-post comments:** covered. Only `dobbydeps.go:583` and `dobbydeps.go:1042` say a post is untagged.
- **F7, the comments that name the orch as the destination:** every seam field comment is covered: Notice, RunNotices, KnockOff, GateHold, Triage, Intake, Report and RunWatch. There is one gap:

[LOW] Card 10 Intent, the sentence on `dobbyengine/doc.go`. It names only the passages on `Deps.Notice`, `Triage.Post` and the knock-off's `Orch`. It leaves out the package's definition at `internal/dobbyengine/doc.go:8-10`: "The nearest live orch names where the hub wiring sends the dobby's lines". Many comments lean on that definition, including `describe.go:197`, `landnotice.go:1`, `runwatch.go:2`, `intake.go:24` and `passes.go:582`. Once card 10 lands, the hub wiring hands those lines to the module rather than sending them to that orch, so the definition goes stale.

I created no throwaway repository.

Tool calls:
1. Read the `fileLengthRatchet` entries in `cmd/lym/filelength_test.go:27-60`. My context held only three of them.
2. Grepped dobbyengine comments that say "nearest live orch" or "to the orch". My context had only the doc.go excerpt and one gatehold line.
3. Grepped creelengine and creelcli for comments about program-held messages, and beamcli for untagged posts. My context had only the two comments in `verbs.go`.
4. Located `loomCLI.wire`, the orchcli notify functions and their callers, and read the head of `dobbyengine/doc.go`. That was to check card 6's sites against the ratchet list and the doc's definition.
