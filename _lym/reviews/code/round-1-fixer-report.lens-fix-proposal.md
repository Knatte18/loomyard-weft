```yaml
lens: fix-proposal
outcome: reported
```

fix-proposal lens: I challenged the proposals carried out for F1–F5. Two LOW findings; none for F2, F4 or F5.

**1. LOW: F1's note, the `report.Notes = append(report.Notes, unasked...)` line in `internal/sourceformat/step.go`**

A successful put-back is now mailed to the parent as a formatting failure.
- `formatArrival.tell` (`internal/loomshed/formatgate.go:50`) posts every note as `<site>: the format step left files unformatted: ...`.
- Case: a branch changes `src/lib.rs`, which declares `mod parser;`, and the untouched `src/parser.rs` is not rustfmt-clean. Each format site then posts `rust: rustfmt changed src/parser.rs without being asked, so it was put back`. The step worked as designed, and the parent has nothing to act on.
- The notes contract at `formatgate.go:64` and `:88` and `internal/loomcli/formatstep.go:19` still reads "one note per language or file it left unformatted". It does not describe this new kind of note.
- The fix would be to log the successful put-back only, and keep notes for the "could not be put back" and "HEAD holds no such file" cases.

**2. LOW: F3, `internal/gateslot/template.yaml:19`**

The `rust` row was added to the scoper list on the `scoper` comment, but the `diff_only` paragraph still says such a call "runs it whole under the none scoper". The `rust` scoper also narrows nothing, so it runs the tier whole too.

Calls made:
- `cat internal/loomcli/formatstep.go` plus a grep for its callers: my context lacked the step's caller.
- Grep for the consumers of `formatStepOf` and `FormatStep`: my context lacked where the notes go.
- Read `internal/loomshed/formatgate.go`: my context lacked how the notes are posted.

I created no throwaway repository.
