```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the fix changed (F2 in `install.go` and `setup.go`).

The re-check failure path holds. `Setup` returns the commands, `installed: true` and the problems with the error. `runSetup` passes them to `ErrFields`, and the readable summary renders fields on a failed envelope too. `runSetup` is the only production caller of `Setup`. The fix added no tests.

Findings:

1. **LOW**: `internal/machinecli/setup.go`, `runSetup`'s new `ErrFields(..., fields)` branch. Every `Setup` refusal now carries a meaningless `setup` object, not only the re-check failure.
   - Input `lym machine setup --language zig`: `Report` refuses and `Setup` returns `Result{}`. The envelope gains `"setup":{"items":null}`, because `Items` has no `omitempty` (`report.go`, `Result`).
   - The review's `fix` called this "an empty setup object", but it is not empty. In `internal/output/summary.go`, `field` sees a one-key map, so `isEmpty` is false. It prints a bare `setup:` line with nothing under it in the terminal summary.
   - Possible change: add the fields only when `result.Installed`, and use `output.Err` otherwise.

2. **LOW**: the `Result.Installed` field comment in `internal/machinesetup/report.go` is now stale. It says "Installed reports that the install ran, so Items are those of the check after it." The new error result has `Installed: true` and `Items: []Item{}` with no check after it. Only `Setup`'s doc comment was updated.

Tool calls:
- grep for the summary renderer and `Setup` callers: my context lacked both.
- read `internal/clihelp/readable.go`: needed to see how operator output is rendered.
- read `internal/output/summary.go`: needed to see whether fields show when `ok` is false.

I created no throwaway repositories.
