---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/testkit/tmuxrec/save_test.go:46
    summary: The tier0 test pins the Unix wording of the write cause, no such file or directory, so it fails on Windows, where the package's tests also run.
    fix: "In internal/testkit/tmuxrec/save_test.go (package tmuxrec_test), stop comparing the whole error string. Build want as fmt.Sprintf(\"tmuxrec: write recording on host %s: \", host). Fail the test when err is nil, when !strings.HasPrefix(err.Error(), want), or when !errors.Is(err, fs.ErrNotExist). Import errors, io/fs and strings from the standard library. Unverified: that the narrowed test still fails on the old Save. It should, since the old text tmuxrec: write recording: open ... lacks the host prefix."
---

### [MEDIUM] Save test pins the operating system's wording of the write cause

**Location:** `internal/testkit/tmuxrec/save_test.go:46`

**Issue:** `want` holds the full error, ending in `open <path>: no such file or directory`.
That cause text is what Linux and macOS give.
On Windows, `os.WriteFile` into a missing directory reports `The system cannot find the path specified.`.
The package runs on Windows:
- `tmuxkit.Main` has a Windows branch that runs the tests (`internal/testkit/tmuxkit/tmuxkit.go:140`), and the package's `TestMain` runs under it (`testmain_test.go:13`).
- `session.go:104-105` handles Windows' uid of -1.

The test is tier0, with no OS guard, so a Windows gate run fails it.
The behavior it guards is the host prefix and the wrapped cause, not the OS text.
The code-correctness lens raised the same defect at LOW; it is kept once, at MEDIUM, because it breaks a gate tier on a supported platform.

## Rejected

- Hand-edited `source.command` in the four recordings (focus 1): the edit changes the source line, not recorded answers. The board entry says the fixer's successful re-record ran with `--host local`, and the dates are unchanged, so the line now names the command that produced the content, as `pattern/PATTERN-test-stand-ins.md` asks. The summary's claim that the recordings agree with the constant holds.
- Record-command placement (focus 2): `--host local` sets `placeOn` to local through `gateHost`, and `farmBar` then bars the farm before any lease. `rerunAfterFarm` runs only after a farm attempt, so the run, its fallback and its rerun stay on this machine. Cobra takes the flag before the package and passes everything after `--` through. No doc, stencil or pattern file spells this record command. `ghrec`'s tier-3 command is left out on purpose, and the board entry names only the tmux recordings.
- Raw hostname in the save error (focus 3): `machinename.Hostname` is the sanctioned raw-hostname reader for display text, and `session.go:99` already uses it in this package. `PATTERN-owner-machine` governs owner comparisons, not a diagnostic. The hostname-read failure path keeps the write cause with `%w`.
- Test economy (focus 4): one new test covers a behavior no other test reaches. `TestRecordings_RealTmux` hits the failure only when a tier2 run is placed off the machine. Taking the expected host from `machinename.Hostname` reads environment data, not the code's formula, so the test is not tautological.
- Root-Cause trailer (focus 5): `ea1a1049f` carries it and names the defect its own diff removes, `Save` wrapping the write failure with no host. The record-command commit fixes a stale doc string, not a bug with a root cause of its own. The rubric needs the trailer on at least one commit, and one has it.
- Comments and summary (focus 6): the package doc line, the `Save` doc and the `recordCommand` comment each match the code. The summary's claims hold, including that the old error read `tmuxrec: write recording: open …`. The `two-way` door and `testkit` blast radius fit a diff that changes only a test kit and its fixtures. No other binary reads them.
