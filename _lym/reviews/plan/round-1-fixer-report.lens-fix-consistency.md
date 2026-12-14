```yaml
lens: fix-consistency
outcome: reported
```

Task: consistency check of this round's plan-fix change set against its surroundings.

1. **MEDIUM**: card 9, `hub` bullet and the `Install` context sentence. "so an end never reads as a failed probe" is false for an end through `runproc.EndRole`.
   - EndRole signals the listener's descendants and process-group members as well as the listener (`internal/runproc/end.go`: `planRecords` adds children and group members, and `runUnits` sends SIGTERM to every unit).
   - The probe child therefore gets SIGTERM even though the listener's `Install` context is `WithoutCancel`.
   - `Install` sees a failed probe, records the serial as refused and returns `*ProbeError`.
   - Card 10's replacing start and `startFarmListener` both end a listener through EndRole when it has no active run, which includes one that is mid-probe.
   - "a SIGTERM whose install ends within `runproc.EndRole`'s grace" has the same hole.

2. **LOW**: card 10, important kinds. The `internal/hubevents/doc.go` sentence was added to the card, but its twin was not.
   - `internal/reportcli/digest.go:54` (the `--important` help) and `:129` (the flag text) also list "knock-offs, landings, run starts".
   - No card names that file, so both go stale when `KindReleaseRefused` joins `importantKinds`.

3. **LOW**: card 9, `offer` bullet. The verdicts that now clear or reseed `ReleaseDown` are not said to write the record.
   - The text reads "no install and current log and record no event; dev and refused set the farm's `ReleaseDown` and write the record".
   - The lifecycle bullet has current and install clear `ReleaseDown`, and no install reseed it.
   - If those paths do not write the record, `DownReason` keeps reporting a cause that `newRelay` no longer refuses on.

4. **LOW**: card 1, `ImpactSummary`. "Adds names and background bullets only" is stale, since the card's Edit list now also rewrites the `CredentialDirName` comment and the matching sentence in `internal/lymdirs/doc.go`.

Tool calls (1):
- A grep of `docs`, `pattern`, `internal` and `plugins` for other statements of the important kinds. My context held only `internal/hubevents`.

I created no throwaway repositories.
