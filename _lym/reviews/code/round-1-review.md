---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: internal/shuttleengine/template.yaml:15
    summary: The shipped tenting key comment still calls tenter the standalone confinement program looked up on PATH, names tenter approve without lym, and speaks of none on PATH and of tenter being installed.
    fix: "In the comment after `tenting: false` on internal/shuttleengine/template.yaml:15, keep every other clause and make four edits. Replace `inside tenter, the standalone confinement program, looked up on PATH at each launch,` with `inside tenter, which the lym binary runs as lym tenter,`. Replace `not approved with tenter approve` with `not approved with lym tenter approve`. Replace `with it on and no tenter to run, off Linux or with none on PATH, a session starts without tenter` with `with it on and no lym binary to run tenter, as off Linux, a session starts without tenter`. Replace `off starts every session as before, whether or not tenter is installed;` with `off starts every session as before;`."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md#Merge danger
    summary: The blast radius `sessions` names less than the diff can break, because a wrong dispatch or a wrong not-enforced prefix also stops every confined code run while shuttle.tenting is on. That covers gate tier commands and build steps, Verify lines, drift, the hardener's deploy and the rename checks.
    fix: "In _lym/landing/summary.md under `## Merge danger`, change the line `**Blast radius:** sessions` to `**Blast radius:** tenting`. In the prose under it, change the sentence that opens `A wrong dispatch, or a wrong` so it names confined code runs too: `A wrong dispatch, or a wrong not enforced prefix, would stop or mislabel every confined session start and every confined code run, such as a gate tier, while shuttle.tenting is on.`"
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/shuttleengine/doc.go:101
    summary: The code-run paragraph still says no `tenter` found, and docs/overview.md:779 still says no `tenter`, while the diff rewrote their sibling lines to name the lym binary.
    fix: "On internal/shuttleengine/doc.go:101 replace the words from `With the switch on and no` through `or a check start tenter refuses,` with `With the switch on and no lym binary to run tenter, as off Linux, or a check start tenter refuses,`. On docs/overview.md:779 replace the words from `With the switch on and no` through `or a start tenter refuses,` with `With the switch on and no lym binary to run tenter, as off Linux, or a start tenter refuses,`."
  - id: F4
    severity: LOW
    class: consistency
    origin: handler
    location: cmd/lym/main.go:83
    summary: The dispatch comment says tenter's command runs ahead of every log setup of lym's own, but the logger's package initialiser has already set the level and opened LYM_LOG_FILE by the time main runs.
    fix: "Replace the two comment lines above the dispatch in main (cmd/lym/main.go:83-84) with: `// tenter's command runs in this process, and in the processes of this binary it starts, before its restriction,` and `// so it runs ahead of the root's hooks, flags, log setup and exit steps; only package initialisers run before it.`"
  - id: F5
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/websterengine/beginbatch_test.go:75
    summary: Test fixtures still make up the old message text (no tenter is on PATH, install tenter), which no production path can now give.
    fix: "In internal/websterengine/beginbatch_test.go:75 change the made-up cause to `the path of the running lym binary, which runs tenter, does not resolve; way forward: run lym from its installed binary on Linux`, and its expectation on line 81 to `way forward: run lym from its installed binary on Linux, then re-run`, keeping the rest of that expected string as it stands. In internal/driftengine/compare_test.go:74 and :77, internal/driftengine/capture_test.go:749 and :754, and internal/languageconfig/renamecheck_run_test.go:38 and :64, replace `no tenter is on PATH` with `no lym binary runs tenter` in both the made-up error and its expected text. Unverified: that the beginbatch row's way-forward assertion still matches once the cause text changes; re-run the package's test after the edit."
---

The diff does what the goal asks.
`main` sends a first argument `tenter` to tenter's own command, mounted under a `lym` parent, before `newRoot` is built.
`cobra.EnableTraverseRunHooks`, the root hooks, `gitexec.SetKillReporter` and `lymtemp.Remove` stay off that path.
tenter's role re-execs reach the same dispatch through `roleCommand`.
`internal/tenting` renders `<lym> tenter run`, finds the running binary through `selfexec.LymBinary`, and still unwraps the old stored shape.
The leak test pins the initialisers' environment and descriptors on a child copy of the test binary, which links every package `main` links.
Every finding is a stale text or a description gap; none blocks.

### [MEDIUM] Shipped tenting key comment still describes a standalone tenter on PATH

**Location:** internal/shuttleengine/template.yaml:15

**Issue:** The comment on the `tenting` key in the shipped template still says tenter is "the standalone confinement program, looked up on PATH at each launch".
It names "tenter approve" without `lym`, still says "off Linux or with none on PATH", and still says "whether or not tenter is installed".
After this diff, `tenting.Look` answers the running lym binary and `ApproveLine` names `lym tenter approve`, so every one of those clauses is wrong for a reader of the hub config.

### [MEDIUM] Blast radius names only sessions

**Location:** _lym/landing/summary.md#Merge danger

**Issue:** The change description's blast radius is `sessions`, and its prose speaks only of confined session starts.
`codeRunConfinement` serves gate tier commands and build steps, plan Verify lines, drift's capture and compare, the hardener's deploy and the rename checks.
Each runs through `Confinement.Line` or `Argv` and the same check start, so each now renders `lym tenter run` and parses `lym tenter: not enforced:`.
With `shuttle.tenting` on, a wrong dispatch or prefix would refuse every one of them, gate runs included, not only sessions.

### [LOW] Two code-run sentences still say "no tenter"

**Location:** internal/shuttleengine/doc.go:101

**Issue:** `internal/shuttleengine/doc.go:101` still reads "With the switch on and no `tenter` found", and `docs/overview.md:779` still reads "With the switch on and no `tenter`".
The diff rewrote their sibling sentences, at `doc.go:83` and `overview.md:769` and `:1190`, to "no lym binary to run tenter, as off Linux".

### [LOW] main's dispatch comment overstates what runs before tenter

**Location:** cmd/lym/main.go:83

**Issue:** The comment says tenter's command "runs ahead of every hook, flag, log setup and exit step of lym's own".
`logger`'s `init` (`internal/logger/logger.go:300-323`) sets the level from `LYM_LOG_LEVEL` and opens `LYM_LOG_FILE` before `main` runs, on the tenter path too.
That is the log setup the goal accepts and the new leak test drives.
`PATTERN-cli-cobra`'s wording, "none of the root's hooks, flags, log setup or exit steps", is precise; the comment in main is not.

### [NIT] Test fixtures still make up the old way-forward text

**Location:** internal/websterengine/beginbatch_test.go:75

**Issue:** Fixtures in `websterengine`, `driftengine` and `languageconfig` tests make up errors reading "no tenter is on PATH" and "install tenter".
They pass, since the text is each fixture's own, but they no longer mirror any message production can give.

## Rejected

- Focus point on whether the leak test measures the production path, code-correctness's case run: not a defect.
  The child is a copy of the `cmd/lym` test binary, which compiles package `main` and so links every package `main` imports, tenter's `cli` included.
  It runs every initialiser production runs, plus test packages' ones, which could only add false failures.
  `runTenter` itself sets no variable and opens no file.
- Focus point on comparing descriptors by number: sound.
  A non-close-on-exec descriptor of the parent stays open in the child at the same number, so a leak cannot land on an excluded number.
- Focus point on `LYM_LOG_FILE`: the logger's `init` calls `configureFromEnv`, which opens the file (`internal/logger/logger.go:300-323`), so the test drives that open.
- `Absence` misreports the reason under go test (code-correctness NIT): rejected.
  Under go test the PATH stub plays the lym binary, so "the lym binary does not resolve" is the stand-in's meaning.
  No test asserts that text, and production on Linux answers `""` only when the binary does not resolve.
- `Look`'s go-test branch leaving `selfexec.LymBinary` untested: no finding.
  `LymBinary` refuses the running test binary by design and is pinned in `internal/selfexec`, so the branch is the only way a unit test reaches a confined start.
  The stubs in hardencli and gatecli skip to `--` and are indifferent to the new `tenter run` argument shape, while `cardverify`'s `TestRunner` pins it.
- `Unwrap`'s reworked parse: correct for the new shape, the old shape, the config-dir and placeholder forms, and the refused `reed run` and `tenterrun` lines.
  `TestUnwrap` holds the old shape with and without placeholders.
- go.mod pseudo-version: no merge danger beyond the declared one-way door, and no departure trailer is needed.
  The pin is a pushed commit with its go.sum hashes, no PATTERN entry governs dependency pins, and the commit message gives the reason.
- PATTERN-closed-area's "holding no Landlock or seccomp code": the code the binary now links is tenter's module, not lym's own, so the rule holds.
- runTenter's stdout: `lym tenter init` and the probe roles write to the process's stdout, which `main` leaves as `os.Stdout`.
  The doc line "The command writes its lines to stderr" refers to its failure lines and matches tenter's `printLine`.
  runTenter's own fallback line opens with `lym tenter:`, as tenter's `mountPoint` name does.
