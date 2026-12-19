```yaml
lens: existing-paths
outcome: reported
```

Lens: existing-paths. I traced the code that already reads or writes what each decision changes.

**Findings**

1. **MEDIUM, D5/D8 (allowlist entries keyed on test file paths).** `cmd/lym/tiersleep_test.go` holds an allowlist entry keyed on `internal/loomcli/validateprogress_test.go`. Its reason is that the file's sleeps run on a synctest fake clock. D3 and D5 fold and rename `loomcli` test files. If that test moves into another file, the entry no longer matches, and the tier-sleep guard flags the moved sleeps. D8 covers comments, `doc.go`, pattern backgrounds and inventory rows, but not path-keyed allowlists in `cmd/lym` guards. Fix: D8 also covers any guard allowlist entry keyed on a test file the cut moves or removes, and that entry follows the file.

2. **LOW, D8 (keep reasons in other packages).** Two `//testtiming:keep` reasons outside the six packages cite `internal/loomcli/cli_test.go names this test`. They sit in `internal/burlercli/wiring_test.go` and `internal/webstercli/wiring_test.go`. If the cut drops or moves what `cli_test.go` names, those reasons go stale, and `cmd/testtiming`'s `ScanKeeps` keeps printing them under "Kept". D8 only covers text naming a test the cut removes, not text in other packages that cites a file of the six. Fix: D8 also reaches comments and keep reasons in other packages that cite a test file of the six.

3. **LOW, D2 (`planglyph` failure mapping).** `Delta` has a precedence rule: a captured git failure outranks quarry's answer, even a successful one, and is returned as a plain error. A quarry error alone is wrapped in `ErrQuarryUnavailable`. Its readers are `internal/websterengine/runlevel.go`, `internal/loomcli/validate.go`, `internal/runplan/conflict.go` and `internal/planindex`, which branch on `errors.Is(ErrQuarryUnavailable)`. They survive only if the pure function keeps both the precedence and the wrapping. D2 describes the move as mapping "a failed or answerless git run" and does not name the precedence. Also, the decision about whether a run failed "other than by git rejecting it" is made in the git runner that `openRepoWithGit` builds, not at `Delta`. So the move may leave the real rule in I/O code. Fix: name the precedence as part of the moved rule, and say which classification (the runner's or `Delta`'s) the function takes.

**Paths traced**

- **D2, `burlerengine` outcome mapping → `internal/testkit/shedfake`.** The kit imports `burlerengine.ReviewResult` and `FixResult` and keeps its own shuttle fake. It survives: D2 changes no exported type, and the Scope keeps kits as they are.
- **D2, `planglyph` → `ErrQuarryUnavailable` readers.** It survives if the wrapping is kept (see finding 3).
- **D3, `burlerengine` `fakeShuttle`.** `internal/seatengine` has its own separate `fakeShuttle`, which is unaffected. Survives.
- **D4, `builderCallCap`.** Only `internal/loomcli/builderbudget_test.go` reads it, and `internal/fabricengine` has its own cap. A later parent landing that adds a `loomcli` builder site fails the lowered cap, which is the intended ratchet. Survives.
- **D4, D5, the `planparser` and `planglyph` guards.** The `//lym:watch` patterns in `internal/planparser/shape_enforcement_test.go` match `internal/planparser/*.go` and `internal/planglyph/*.go` by glob, so renamed test files stay watched. Survives.
- **D5, D8, `cmd/testtiming` and `docs/benchmarks/test-redundancy.md`.** `cmd/testtiming/redundancy.go` writes the report and reads keep markers from source. No guard reads test names back from the report. Survives, and the report goes stale as D8 accepts.
- **D5, the `tier1` kept-copies test in `burlerengine`.** It dispatches a re-exec through `TestMain`, so the rig fold of D3 must keep that `TestMain` branch. Survives, since D5 keeps the test.
- **D6, cost baselines.** A `finalize` call lowers a baseline the package now beats, and nothing raises one. Survives.
- **D7, tier lint and `cmd/lym/tierpurity_test.go`.** These read every changed test file's tier. Survives.

**Tool calls**

- Grepped for Go readers of `test-redundancy.md`, `builderCallCap` and kits that import the six packages. My context did not show who reads the cap or the report.
- Grepped the `ErrQuarryUnavailable` sites and readers. My context did not hold where D2's `planglyph` mapping lives or who consumes it.
- Grepped `cmd/testtiming`'s keep handling and the `fakeShuttle` users outside `burlerengine`. These were needed to judge D3 and D5 against existing readers.
- Read the top 60 lines of `internal/planglyph/delta.go` to see the actual failure-mapping precedence D2 moves.
- Grepped `cmd/testtiming/redundancy.go`'s keep handling and the `shedfake` imports. This confirmed that `shedfake` depends on `burlerengine`'s exported result types.
- Grepped the guards' `//lym:watch` and `//lym:guard` lines, and outside references to test file paths of the six packages. My context lacked the allowlists and keep reasons that cite those paths.
