```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I ran each function and branch the diff adds or changes on a concrete input.

**Per function or branch: the case I ran, and the verdict**

- `tenting.StartLabel`
  - `boltDir=""`: returns `""`, so no flag is written. Correct.
  - `/x/foo-LYMHUB/_bolt` with run `w`: returns `foo/w`. Correct.
  - A hub plus worktree over 256 bytes: cut to 256, and a partial rune is dropped. Correct. The hub part can never be cut, since a directory name is at most 255 bytes and loses `-LYMHUB`.
  - A hub directory with a control character or invalid UTF-8: the label's hub differs from the dobby's `HubName`. `strings.Map` also turns invalid bytes into U+FFFD, so the later `ToValidUTF8` does nothing there. Defect, finding F2.
- `tenting.ParseStartLabel`
  - `""`: `ok` is false. Correct.
  - `foo/` (strand unset): hub `foo`, run `""`, `ok` true. Correct.
  - `/x`: hub is empty, so `ok` is false and the event takes the unlabelled path. Correct.
  - `nosep`: `ok` is false. Correct.
- `Confinement.labelWords`
  - `Label=""`: nil. Correct.
  - A plain label: `--label 'hub/w'`. Correct.
  - PaneStrand with label `it's/w`: `--label 'it'\''s/'"${LYM_STRAND_NAME}"`. Correct for POSIX.
  - PaneStrand with `LYM_STRAND_NAME` unset: the value is `hub/`, which tenter accepts because it is not empty. Correct.
  - PaneStrand with a long hub plus strand: the pane form is never cut, so a total over 256 bytes makes tenter refuse the session start. Defect, finding F1.
- `cutLabel` / `cutTenterStart`
  - The pane form after `--set` words: read past. Correct.
  - A plain label with no sets: read past. Correct.
  - A label with an escaped quote: read past through `cutQuoted`. Correct.
  - No label: `rest` comes back unchanged. Correct.
  - `--label ` with an unquoted value: `ok` is false, so the line comes back unchanged with false. Correct.
- `Confinement.runArgs` / `Argv`
  - An empty label is omitted, which matters because tenter refuses an empty `--label`. Correct.
  - PaneStrand passes the label as it stands, so a check start is labelled `hub/&lt;worktree&gt;`. Correct.
- `shuttleengine.AgentConfinement`
  - `ForAgent` fails: the error returns with no partial confinement. Correct.
  - `boltDir=""`: no label. Correct.
  - A task worktree: labelled `hub/&lt;slug&gt;`. Correct.
- `checkTenterStart` / `reviveLine`: PaneStrand is set after `tentConfinement`, so `Cmd`, `ResumeCmd` and the revival line all carry the pane label. `Unwrap` reads past an older stored label before rewrapping. Correct.
- `budgetSource.foreign` / `alertDestination`
  - A foreign event: the cursor moves past it before the day-cap logic, so another hub's events take none of this hub's daily lines. Correct.
  - An own-hub event: alerted. Correct.
  - An unlabelled event: alerted. Correct.
- `tenterBudgetLine`
  - A labelled event with an empty run: `tenter start S in hub X, read from P`. Correct.
  - A labelled event with a run: matches the test's line. Correct.
  - An unlabelled event: old wording. Correct.
  - The label text is not sanitised, but tenter's `checkStartLabel` refuses control characters, so it is safe.
- `labelWords` under pwsh: renders `'hub/'"$env:LYM_STRAND_NAME"`. PowerShell splits an argument that opens with a quoted string, so this would be two arguments. It cannot be reached, though: tenting runs only on Linux, where `shell.ForGOOS` gives POSIX. Not a defect.

**Findings**

- **F1.** LOW, class `design`, at `internal/tenting/startlabel.go:69` (`labelWords`).
  The pane label `'&lt;hub&gt;/'"${LYM_STRAND_NAME}"` gets no byte cut. tenter v0.17.0 refuses a label over 256 bytes, so a hub name plus strand name over that limit refuses every session start and revival. The fallback `StartLabel` applies to code runs is missing here.
  Evidence: `startlabel.go:69`, and tenter v0.17.0 `cli/command.go:544-545`.
- **F2.** LOW, class `design`, at `internal/tenting/startlabel.go:37-42` against `internal/hubgeom/dobbygeom.go:62`.
  `StartLabel` drops control characters and maps invalid UTF-8 to U+FFFD in the hub name, but the dobby's `HubName` keeps the raw directory name. For such a hub directory, `foreign` judges the hub's own labelled starts foreign and drops their alerts.
  Evidence: `startlabel.go:37-42`, `dobbygeom.go:62` and `tenterbudget.go:186-188`.

**Tool calls**

1. `internal/tenting/paneline.go` `skipQuoted`, `cutQuoted` and `cutTenterStart`; `lineInTenter` in `tenter.go`; the location of `Argv` and `runArgs`. My context lacked how `cutQuoted` ends a word, and which form, line or argument list, the session's pane line and its check start take.

I created no throwaway repository.
