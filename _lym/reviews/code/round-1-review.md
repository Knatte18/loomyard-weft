---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/loomcli/wiring.go:954
    summary: "The added `GuardCommand:` line grows `internal/loomcli/wiring.go` to 1664 lines, past its `PATTERN-file-length` ratchet entry of 1663, and `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` fails on this tree."
    fix: "Bring `internal/loomcli/wiring.go` back to 1663 lines or fewer: it starts at 1664 and the bar is the ratchet entry `\"internal/loomcli/wiring.go\": 1663` at `cmd/lym/filelength_test.go:46`, which may only go down, never up. Keep the `GuardCommand: guardCallSource(fabricengine.ConfigDirs(location)),` line in the `shedrecipe.Env` literal and remove one line elsewhere in the file. One verified candidate is the comment `// RunScratchDir is the directory the step envelope reports as scratch_dir.` at `internal/loomcli/wiring.go:947`, above `RunScratchDir: shedrun.ScratchDir(location, c.runID),`: it holds no behaviour. If you cut a line in a way that takes the file below 1663, lower the ratchet entry to the new count in the same commit. Check with `lym gate test --tier 0 ./cmd/lym -- -run '^TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet$'`."
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: cmd/lym/clitree_test.go:321
    summary: "The new `//lym:only darn-guards parent-align finalize` markers on `TestCLIForm_EveryCommand` and `TestOverview_RealFilePassesCheck` hold both tests back at every other gate key. Card, batch, webster, webster-fix, darn-write, code-burler-fix, harden-*, pr-review and adopt calls ran them before and now skip them, which narrows the gates the entry says the change leaves alone."
    fix: "In `cmd/lym/clitree_test.go:321` and `internal/pattern/overview_test.go:15`, make the marker name every gate key whose call ran the test before, beside the three it names now: `//lym:only card batch webster webster-fix darn-write code-burler-fix harden-burler-fix harden-live pr-review adopt darn-guards parent-align finalize`. Each of those keys is declared in `internal/gateslot/template.yaml:40-52`, the base layer, so the marker refuses no call (`internal/gatecore/marked.go:68-75`). Leave `upkeep` out: that key's scope is marked, so it never ran an unmarked test. Change nothing else in the two tests. The 26 guards whose marker already read `parent-align finalize` before the diff stay as the diff leaves them."
  - id: F3
    severity: BLOCKING
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-test-speed.md:172
    summary: "The `PATTERN-test-speed` background, which the entry's rule `markers per the background` points at, still says each whole-repository `cmd/lym` guard, the tree-sitter link check and the Linux cross-compile name `parent-align finalize`. Its Gate keys table has no `darn-guards` row, and no marker bullet covers the newly marked CLI form and overview checks."
    fix: "Edit `pattern/PATTERN-test-speed.md`. (1) In the Gate keys table (lines 57-68), add a row after the `upkeep` row: `| \\`darn-guards\\` | Darn-Write's guard pass, each time its verify gate passes; a failure goes to the row's cold gate fixer, never to the writer | \\`marked\\`, declared by the hub, since the template leaves the key out |`. (2) Rewrite the bullet at lines 172-176 so it says that a whole-repository guard of `cmd/lym` that carries no `//lym:watch` names `darn-guards parent-align finalize`, and so do the tree-sitter link check and the Linux cross-compile. Add a sentence that `darn-guards` runs them in Darn-Write's guard pass, ahead of Code-Review, and that the two landing keys still run them at landing. (3) Add a bullet saying that `TestCLIForm_EveryCommand` and `TestOverview_RealFilePassesCheck` name `darn-guards` beside every key that runs them at the task gates, so the guard pass reaches them without holding them back elsewhere; match the marker F2 settles. Unverified: whether this run's rules require a background edit to be declared as a PATTERN change in the record first. If they do, the change is the run's parent's to declare."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/loomcli/gatefixer.go:52
    summary: "`guardsNoteFormat` tells the guard fixer to run the guard call wherever the prompt says to run the gate call. So the fixer never runs the `darn-write` call that the `gatefix-body-darn` stencil's `fix_gate` holds, and a fix that breaks the diff's own packages reaches the writer when `guarded` judges the entry again (`internal/gatefixer/rowgate.go:261`)."
    fix: "Reword the `guardsNoteFormat` constant in `internal/loomcli/gatefixer.go` so the fixer runs both calls. Keep its single `%s` for the guard call and its closing blank line. Suggested text, before the trailing newlines: `These failures are the guard pass's, which the row's own gate call does not run. Re-run them with \\`%s\\` first, and fix what that call still reports of them. Then run the row's own gate call as this prompt says, so a guard fix that breaks the diff's own packages is caught before the gate judges the fixer's tree.` Update the constant's doc comment to say the fixer runs the guard call and then the body's own gate call. No stencil change is needed."
  - id: F5
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-gate-slot.md:110
    summary: "The `PATTERN-gate-slot` background lists every site that runs `verifytree.Verify`, the Darn-Write red-first gate included, but not the new Darn-Write guard pass. That pass is a `loomshed.NewVerifyGate` site labelled `<row> guards gate` under the verify hold (`internal/shedrecipe/entries_gatefixer.go:187`)."
    fix: "In `pattern/PATTERN-gate-slot.md`, after the Darn-Write red-first bullet at lines 110-112, add a bullet: `The Darn-Write guard pass is a site too: when the verify element of the darn recipe names \\`guards\\`, the row runs that key's \\`lym gate test --wait --gate <key>\\` call through \\`verifytree.Verify\\` under the verify hold, labelled \\`<row> guards gate\\`, each time its verify gate passes. It keeps its own record entries, so a pass on the same tree skips.` Same declaration caveat as F3."
  - id: F6
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:7
    summary: "The change description claims `Finalize still runs every tier on the whole tree; nothing is narrowed.` The diff's new markers on `TestCLIForm_EveryCommand` and `TestOverview_RealFilePassesCheck` take both tests out of every task gate and the adopt gate (F2). The Markers bullet presents the move as running them with the other guards and does not name the gates they left."
    fix: "Once F2 is fixed, rewrite the Markers bullet in `_lym/landing/summary.md` to say that `TestCLIForm_EveryCommand` and `TestOverview_RealFilePassesCheck` now also name `darn-guards`, beside every key that ran them before. Then the claim that nothing is narrowed holds. If F2 is settled another way, replace `nothing is narrowed` with the gate keys that no longer run the two tests."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatefixer/rowgate.go:228
    summary: "The `guarded` loop has no bound when guard fixers end interrupted. `rowStore.budget` does not count interrupted records (`internal/gatefixer/rowstore.go:125-127`), so when a replacement cannot start, or the replacements pass `interrupted > attempts+1`, the next guard failure spawns another fixer with `spent` unchanged, and that repeats. This breaks the documented bound of at most attempts plus one fixers."
    fix: "In `rowWrap.guarded` in `internal/gatefixer/rowgate.go`, count the guard fixers this closure call spawns in a local variable. Stop spawning once it reaches `w.attempts+1`: log with the existing `the guard pass failed with the fixer budget spent; the entry's pass stands` warning and return `result, nil`. Keep the `spent >= w.attempts+1` check as it is. Add a sentence to the `WrapRowGate` doc comment that one call spawns at most attempts plus one guard fixers, interrupted ones included. A row for this in `AGuardPassFailureGoesToAFixerAndNeverToTheWriter` is optional; unverified whether `fakeFixer` in `internal/gatefixer/rowgate_test.go` can end a fixer interrupted."
  - id: F8
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/shedrecipe/entries_gatefixer.go:179
    summary: "When `env.GuardCommand` fails while the row is built, for example on a declared but unrunnable `darn-guards` key that `guardCallSource` refuses, `resolveGuardsGate` returns the error and the whole Darn-Write row fails to build. The same refusal during a run only logs and lets the pass stand (`internal/gatefixer/rowgate.go:229-233`), so an optional pass can block the writer row."
    fix: "In `resolveGuardsGate` in `internal/shedrecipe/entries_gatefixer.go`, when `env.GuardCommand(key)` returns an error, log a warning through `logger.Warn` and return `nil, nil`: the row then runs no guard pass, and Finalize still runs the guards. The warning names the row, the key and the error. Import `github.com/Knatte18/loomyard/internal/logger` if the file lacks it. Keep the construction errors for a missing `WorktreeRoot`, `VerifyDir` or `GuardCommand` seam as they are. Update the doc comment to say that a refused key read also leaves the row without a guard pass."
  - id: F9
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: cmd/lym/crosscompile_test.go:27
    summary: "The doc comment of `TestCrossCompileLinux` still reads `Only the parent-align and finalize gate keys run it`, while its marker two lines below now also names `darn-guards`."
    fix: "Replace line 27 of `cmd/lym/crosscompile_test.go` with: `// Only the darn-guards, parent-align and finalize gate keys run it; a darn-guards call, and a call of the other two over the whole tree, always does.`"
  - id: F10
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:55
    summary: "The blast radius `darn` covers less than the diff can break. The marker changes act on every `--gate` call in the repository: they decide which keys run the guards, and by the description's own design note, a hub whose `gate.gates` lacks `darn-guards` refuses every `--gate` call over this tree."
    fix: "In `_lym/landing/summary.md`, under `## Merge danger`, change the line `**Blast radius:** darn` to `**Blast radius:** gate`."
---

### [BLOCKING] wiring.go grows past its file-length ratchet entry

**Location:** internal/loomcli/wiring.go:954

**Issue:** The diff adds one line to `internal/loomcli/wiring.go`, taking it from 1663 lines at the merge base to 1664. Its ratchet entry at `cmd/lym/filelength_test.go:46` is 1663, and `PATTERN-file-length` says a listed file may only shrink. Running `lym gate test --tier 0 ./cmd/lym ...` and `lym gate test --gate darn-guards` on this tree both fail `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` with `internal/loomcli/wiring.go: 1664 lines, past its ratchet entry of 1663`. The darn-write key's scope `own` never ran `cmd/lym` on this diff, so no gate reported it. That is the failure mode this task exists to catch.

### [BLOCKING] New markers take the CLI form and overview checks out of every task gate

**Location:** cmd/lym/clitree_test.go:321

**Issue:** `TestCLIForm_EveryCommand` and `TestOverview_RealFilePassesCheck` were unmarked at the merge base. They ran at every gate key whose call reached their package, the darn-write and code-burler-fix keys included whenever `cmd/lym` or `internal/pattern` changed, and at the adopt key's whole-tree call. `PartitionOnlyTests` (`internal/gatecore/marked.go:68-80`) holds back a marked test at every key its marker does not name. With the new marker, only `darn-guards`, `parent-align` and `finalize` run them. A Code-Burler-Fix change that breaks the CLI form now first fails at Finalize: one landing fixer session and a second whole-tree call, the very cost the entry counts. The entry says the change "adds the early guard pass, it narrows nothing".

### [BLOCKING] PATTERN-test-speed background not updated for the darn-guards marker

**Location:** pattern/PATTERN-test-speed.md:172

**Issue:** The `PATTERN-test-speed` entry sets markers "per the background". The background's `Slow checks carry //lym:only` section says each whole-repository `cmd/lym` guard, the tree-sitter link check and the Linux cross-compile name `parent-align finalize`. Every one of them now names `darn-guards parent-align finalize`. The Gate keys table lists every key a site reads and has no row for the new `darn-guards` key and its site. The repository's rule document for the kind of change the diff makes does not land in the same diff.

### [MEDIUM] The guard fixer's note makes it skip the row's own gate call

**Location:** internal/loomcli/gatefixer.go:52

**Issue:** The guard fixer is launched on the `gatefix-body-darn` stencil. That stencil tells it to run `{{.fix_gate}}`, the `darn-write` agent call, before it replies. The `guardsNoteFormat` text at the top of its report says to run the guard call "wherever this prompt says to run the gate call", so the fixer runs the guard call in place of the darn-write call. A guard fix that breaks a test in the diff's own packages goes unseen until `guarded` judges the entry again with `waitThenRun(store, rec, inner, true, true)` (`internal/gatefixer/rowgate.go:261`). That returns the failure to the writer, where the entry wants a guard failure handled by the fixer alone.

### [MEDIUM] PATTERN-gate-slot verify-site list misses the guard pass

**Location:** pattern/PATTERN-gate-slot.md:110

**Issue:** The background lists each `verifytree.Verify` site, the Darn-Write red-first gate among them as its own bullet. `resolveGuardsGate` adds a new site: `loomshed.NewVerifyGate` over the guards key's call, labelled `<row> guards gate`, held by `env.VerifyHold`, with its own record entries in the verify dir. The diff does not add it to the list.

### [MEDIUM] Change description says nothing is narrowed

**Location:** _lym/landing/summary.md:7

**Issue:** The description's opening says "Finalize still runs every tier on the whole tree; nothing is narrowed." Its Markers bullet says the two newly marked tests "now run with the other repository-wide guards: under `darn-guards`, `parent-align` and `finalize`". It never says they stopped running at every other key, which F2 shows they did.

### [LOW] Guard-fixer loop is unbounded over interrupted fixers

**Location:** internal/gatefixer/rowgate.go:228

**Issue:** `budget()` skips records of interrupted fixers. When a guard fixer ends interrupted and `waitReplacingInterrupted` gives up, because a replacement cannot start or the interrupted count passed attempts plus one, `waitThenRun` marks the record interrupted and runs the entry again. If it passes and the guards still fail, `spent` is unchanged, so `spawnFixer(store, spent+1, ...)` spawns another fixer on the same report number. Nothing ends this while fixers keep ending interrupted. `spawning` spawns at most one fixer per arrival and has no such loop. Reaching this needs repeated interruptions, such as killed panes, so it is LOW.

### [LOW] A guards-key config refusal stops the Darn-Write row from building

**Location:** internal/shedrecipe/entries_gatefixer.go:179

**Issue:** `applyGateFixer` calls `resolveGuardsGate` while the row is being built, and that reads `env.GuardCommand(key)` once to decide whether a pass runs. For a declared key, `guardCallSource` returns `cfg.GateCall(key)`, which can refuse, for example on a key listing an undeclared tier. That error fails `darnWriteEntry`, and the writer row cannot be built. During a run, a guard pass that cannot run only logs and lets the entry's pass stand, so the two paths disagree on how optional the pass is.

### [LOW] TestCrossCompileLinux doc comment names only the two landing keys

**Location:** cmd/lym/crosscompile_test.go:27

**Issue:** The comment says only the parent-align and finalize keys run the test. Its marker now names `darn-guards` too, and a `darn-guards` call runs it on every call.

### [LOW] Blast radius names less than the diff can break

**Location:** _lym/landing/summary.md:55

**Issue:** The diff changes which gate keys run the `cmd/lym` and `internal/pattern` checks, and adds a marker key that every `--gate` call over this repository must find in `gate.gates`. Its reach is the gate calls of every site, not darn alone.

## Rejected

- code-affected-set finding 6, that the guard loop breaks the `PATTERN-gate-slot` rule "one fixer per failed evaluation": each guard fixer follows a failed guard evaluation of its own, so the loop keeps to the rule; its unbounded case is F7.
- code-scope finding 2, that only part of `internal/pattern` is covered: `internal/pattern` holds no `//lym:guard` test, and `TestLeafInvariant_AllowlistOnly` scans only its own package's imports. `TestOverview_RealFilePassesCheck` is the package's whole-repository check and the one the study names, so the goal's `internal/pattern` part is built.
