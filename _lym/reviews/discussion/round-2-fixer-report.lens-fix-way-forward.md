```yaml
lens: fix-way-forward
outcome: reported
```

The fix-way-forward lens checked every refusal, next step and test row the fix added: D5's verdict-write refusal, D6's full-since rule and its acceptance row, D8's failed-commit path, D9's pusher progress step and the new D5 acceptance row.

**MEDIUM — D5: "a read whose verdict write fails prints no issue text and writes nothing, naming a retry as the way forward."**
For a strand that outlives its intake record, a retry never makes progress.
- D5 already covers this case for writes: "The refusal names the strand's end as the way forward, so a strand that outlives its record writes nothing."
- When the dobby has cleared the record (D4), a `lym board intake list` from that strand has no record to write its verdicts into, so every retry fails the same way.
- The new refusal names a retry where the sibling guard names the strand's end. An agent that follows it loops until its 30-minute timeout.
- The refusal needs to name the strand's end when the record no longer names the strand, and a retry only for a failure on a record that does name it.

**LOW — the D5 acceptance row: "A `lym board intake list --full` from a strand whose intake record cannot be written prints no issue text."**
The row sits under "D5: a tier0 boardengine test writes from an `intake` strand", but the `intake list` verb and its `--full` printing live in `internal/boardcli/intake.go`, not in `boardengine`.
As placed, a boardengine test cannot drive this row. It belongs in a boardcli test, or the bullet has to name where the list's read-and-print lives.
- Evidence: grep for the intake list logic under `internal/boardengine`, `internal/boardcli` and `internal/hubissues` matched only `internal/boardcli/intake.go`. The `--full` flag is at `internal/boardcli/intake.go:74`.

The other new steps hold:
- **D6:** the full-since row can be reached, since the level is recorded on every tick at every level.
- **D8:** a failed commit starts the pusher, and `commitDirty`'s whole-tree commit then takes the line.
- **D9:** the pusher step that reports progress pushes the appended lines on its next pass. The loop ends because the event replayer merges by line id with no losses, and the append's 5-second wait under the push lock cannot deadlock.

I created no throwaway repositories.

Tool calls:
- grep for the intake list logic under `internal/boardengine`, `internal/boardcli` and `internal/hubissues`, to find which package the new D5 acceptance row's verb lives in; my context held only the `--full` flag line.
