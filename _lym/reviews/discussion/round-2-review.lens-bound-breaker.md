```yaml
lens: bound-breaker
outcome: reported
```

I reviewed the round-2 decision record under the bound-breaker lens: I attacked its bounds, guarantees and claims about existing code.

**Claims attacked:**
- D3, the farmserve rig build constraints: held. No helper declared in a `*_linux_test.go` file is used by an unconstrained file. The connect-and-lease helpers (`pipeDial` in `serve_test.go:69`, `callerPair` in `connection_test.go:76`, `awaited` in `update_test.go:34`) are also used by `_linux` files, so an unconstrained rig file covers every user.
- D5/D6, one keep line per folded table: held. `internal/testcover/keep.go:26-61` `ScanKeeps` maps one reason per top-level test, and one `//testtiming:keep` above the table is valid.
- D6, "fold into one tier0 table": held only as a serial table. The fold set mixes `t.Setenv` and `t.Chdir` tests (`main_test.go:46,65`, `exitcode_test.go:38,106,136`) with `t.Parallel` tests (`main_test.go:123,164,204,241`, `jsonhelp_test.go:180`, `shortcuts_test.go:66`). `t.Setenv` panics under a parallel parent, so the table cannot run in parallel. This is an unstated cost, not a break.
- D6, the gate-key bound for the fold set: held. None of the six fold-set files carries a `//lym:` marker.
- D5 Kept, "no gate runs a test as root", so the root refusal keeps its tier0 row: held (`probe_test.go:37`).
- D5 Kept, the install-dir mask and no capability in `TestRunnerNamespacesAndMounts`: held (`namespace_integration_linux_test.go:79-83,126`).
- D2, "every test of `internal/orchengine` is tier0": held. Only `fakecreel_test.go` and `testmain_test.go` lack `Require(t, 0)`, and neither declares a test.
- D7, `latest.measured` at or after the call start proves the package ran: held (`internal/gatecli/report.go:328-332` and `519-538`).
- D8, "`docs/benchmarks/test-redundancy.md` stays as it is", with the Added-after-Discussion command in force: **broken** (F-a).
- Added entry, the redundancy command reaches each of the six packages: **broken for `lymnet/farmserve`** (F-b).
- Added entry, "the report run after the cut is the proof that no deleted test was the only holder of a rule": **broken** (F-c).
- Shell guard refusing the entry's `go run ./cmd/testtiming`: not confirmed. The raw-go row matches only `go test`, `build` and `vet` (`internal/shellguard/rows.go:555-560`), so I attacked nothing further.

**Findings:**

F-a. MEDIUM, consistency, `_lym/discussion/decision-record.md:201` (D8's last bullet, against the Added-after-Discussion entry at line 207).
- Summary: the entry's command splices into the tracked `docs/benchmarks/test-redundancy.md`, though D8 says that report stays as it is.
- Counterexample: `go run ./cmd/testtiming -redundancy -tags integration,tmux -pkg ./internal/beamcli` with no `-out` writes to `defaultRedundancyOut`, which is `docs/benchmarks/test-redundancy.md` (`cmd/testtiming/redundancy.go:20`, `main.go:146`).
- The file exists, and its header tags are `integration,tmux` (`docs/benchmarks/test-redundancy.md:3`). So `requireSameTags` passes (`cmd/testtiming/splice.go:34-43`), and the run rewrites the header and that package's section in place (`redundancy.go:200-228`).
- Each per-package card edits the tracked report, which contradicts D8.
- Fix: in D8 or Notes for the plan writer, state that the deletion cards run the command with `-out` naming a file under `.scratch/`, so the tracked report stays unchanged.

F-b. MEDIUM, design, `_lym/discussion/decision-record.md:207` (the Added-after-Discussion entry, as it applies to `lymnet/farmserve` in D5).
- Summary: the command the entry names cannot list `lymnet/farmserve`'s tests, so that package's deletion card has no list to work from.
- Counterexample: `lymnet` is its own module (`lymnet/go.mod`), and `lymnet/cmd` does not exist. `runRedundancy` "must run from the module root" and resolves `-pkg` through the root module's package list (`redundancy.go:193-216`).
- So `-pkg ./lymnet/farmserve` run from the root module names a package outside the main module, and the lymnet module has no `cmd/testtiming` to run.
- The writer cannot settle this by editing the parent's entry. It can say how `lymnet/farmserve`'s deletions are chosen, by D5's criteria alone, or ask the parent.
- Fix: record that `lymnet/farmserve` is outside the root module and that the command does not reach it. State what its deletion card works from instead.

F-c. MEDIUM, design, `_lym/discussion/decision-record.md:207` (the Added-after-Discussion entry's proof clause, against the `Review: D5` criterion at line 252).
- Summary: a redundancy report run after the cut cannot show that no deleted test held a rule alone.
- Counterexample: the report measures only the tests that exist when it runs. It judges each test by whether its covered blocks are also covered by other tests of its package (`redundancy.go:95-110`).
- The report itself says that coverage blocks do not see assertions (`docs/benchmarks/test-redundancy.md:5`).
- If a test whose exit-code assertion was unique is deleted, the post-cut report has no row for it and covers the same blocks, so it shows nothing.
- Fix: say in the record that the proof is the before-cut report, which listed each deleted test as a candidate with its covering tests, together with D5's per-deleted-test list. Drop the post-cut report as proof.

Note to the handler: this is an incremental round, which admits new findings only at BLOCKING on a changed hunk. All three findings sit on the Added-after-Discussion hunk. I grade them MEDIUM on the evidence, so drop or rule on them under that rule.

I created no throwaway repositories.

**Tool calls:**
1. Grepped `cmd/testtiming` and `lymnet/testkit/testmain`, and listed the module `go.mod` files: the Added entry's command and module layout were not in context.
2. Read `cmd/testtiming/redundancy.go:193-240` and `95-115` and grepped `internal/shellguard` rows: needed the `-pkg` resolution, splice behaviour and guard rows.
3. Read the head of `docs/benchmarks/test-redundancy.md`, `lymnet/cmd` and `splice.go`'s `requireSameTags`: needed the tags match and the module's commands.
4. Grepped the `rawGo` patterns in `internal/shellguard/rows.go`: to check whether the entry's `go run` is refused.
5. Read `internal/shellguard/rows.go:540-600`: the guard pattern itself.
6. Checked `lymnet/farmserve` for `_linux` helpers used by unconstrained files: D3's build-constraint bound, one hop past the manifest.
