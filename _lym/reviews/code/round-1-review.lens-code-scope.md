```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to the decision that asks for it, and each decision to the changes that build it.

**Decisions.** The answer key is the decision record alone: the goal points of the board entry plus one `Added after Discussion` entry.
- **G1:** every tented session's policy holds the autorun paths read-only. The Added-after-Discussion entry (A1) defers this until tenter's test data changes and files a board note instead.
- **G2:** a landing refuses a diff that adds or changes a listed path, naming the paths, unless the operator approves it from a host shell.
- **G3:** the paths live in one list in lym, so a newly found trigger file is one line.
- **G4:** this closes auto-run on open only, not code an editor extension runs by design.
- **A1 (parent, 2026-12-13):** one Go list, the Finalize refusal, and an approval verb that refuses inside a tent. No check-start guard. The `grants.yaml` `read_only` entries wait, filed as a board note.

**Changes → decision**
- **C1** `internal/autorunfiles` (`doc.go`, `autorunfiles.go`, `autorunfiles_test.go`, `testmain_test.go`): the one list and `Touched`. Traces to G3 and A1. The list covers only files run on open or on entry, and `doc.go` states the G4 bound.
- **C2** `internal/landingshed`: `autorun.go` (`autorunStop`, `AutorunFilesChanged`, the approval record), the `Deps.AutorunApproval` field, the `autorunStop` call in the `Finalize.Call` loop, the doc lines in `doc.go` and the `Call` comment, and `autorun_test.go`. Traces to G2 and A1 (the Finalize refusal).
- **C3** `internal/loomcli`: `autorunapprove.go` and its test, the `cli.go` registration, the `doc.go` entry, plus the `README.md` row. Traces to G2 ("unless the operator approves it from a host shell") and A1 (an approval verb that refuses inside a tent).
- **C4** the `lymdirs` constants `AutorunApprovalDirName`, `AutorunApprovalFileName` and `AutorunApprovalLockName`, and the bullet in `pattern/PATTERN-lym-files.md`. Forced by C3: under PATTERN-lym-files, a user-state directory must be named in `lymdirs` and listed in that document.
- **C5** wiring: `AutorunApproval: autorunApprovalReader(l)` in `landingdeps.go`, the `intentionallyNil` row in `wiring_seams_test.go`, and the two entries in the `seam_enforcement_test.go` import allowlist. Forced by C2 and C3, and both widened checks carry `Loosened-Check` trailers in commit d7c4237.
- **C6** `docs/overview.md`, two lines on the Finalize halt. Forced by C2, since the doc describes Finalize's steps.
- **C7** comment trims: the `NewFinalize` doc and the commit-status comment in `finalize.go`, and the header in `landingdeps.go`, plus the `filelength_test.go` ratchet lowered from 1621 to 1620. Forced by PATTERN-file-length, because both files are on the ratchet and may only shrink:
  - `finalize.go` gains 4 lines (3 for the call, 1 doc line) and loses 5 to the trims, a net change of −1, which matches the new ratchet entry.
  - `landingdeps.go` gains 1 wiring line and loses 1 header line, so it stays at 1294.

**Decision → changes**
- **G1:** deferred by A1; correctly absent from the diff. The board note A1 asks for is filed through `lym board`, outside the committed diff, so I could not verify it from the diff. The change description claims it is filed.
- **G2:** C2, C3, C6.
- **G3:** C1.
- **G4:** C1, as a bound stated in `doc.go`.
- **A1:** C1, C2, C3. No check-start guard and no `grants.yaml` entry, as the entry rules.

**Findings:** none. Every change traces to a decision or is forced by one that does, and every decision the diff can build is built.

Tool calls: none; my inherited context held everything this lens needed. I created no throwaway repositories.
