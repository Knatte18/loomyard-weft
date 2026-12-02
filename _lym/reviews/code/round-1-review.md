---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-affected-set
    location: contracts/stencils/gatefix/gatefix-body-darn.md:20
    summary: The darn and card fixer bodies forbid any path under _lym, but the fixer's reply file now lives under _lym/kept/gatefix, so the two instructions contradict each other.
    fix: "In contracts/stencils/gatefix/gatefix-body-darn.md:20 and contracts/stencils/gatefix/gatefix-body-card.md:30, change the line \"Change source only, never a path under `_lym`.\" so it exempts the reply file. For example: \"Change source only, and never a path under `_lym` other than the reply file this prompt names.\" Leave the \"Never commit a path under `_lym`\" line at gatefix-body-darn.md:24 as it stands, since the fixer does not commit the reply."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/loomcli/gatefixer.go#rowVisitDir
    summary: A fixer left live by an older binary under the old scratch gatefix directory is never read again after the upgrade. A restarted driver spawns a second fixer beside it and never marks the old record terminal.
    fix: "Give gateFixerInputs the old scratch root again, as shedrun.ScratchDir(location, c.runID) joined with \"gatefix\", set in internal/loomcli/wiring.go next to fixerRecordsDir. In rowVisitDir, after computing the kept visit directory, check whether it is missing while the same-named directory exists under the old root. If so, os.Rename the old visit directory onto the new path, creating the parent first, and on failure return an error that names both paths. Add a row to TestRowVisitDir that seeds an old-root visit directory holding a records.json and asserts it is found at the new path. Unverified: that .lym and _lym always sit on one filesystem. A rename across filesystems fails, and the error then names the way forward."
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: internal/reportengine/landed.go#keptRecordsAtTag
    summary: lym report landed lists the kept directory's files and one level of subdirectories only. The newly archived gatefix/<visit>/<entry>/ files sit deeper and are never listed, though the index row names the gatefix directory as kept.
    fix: "Make keptRecordsAtTag list every file under the kept directory at any depth: replace the one-level SubdirsAtRevision and FilesInDirAtRevision loop with a recursive walk, either repeating SubdirsAtRevision per level or using the Reader's tree-entry listing where it offers one. Keep the result sorted. Add a gatefix/<visit>/<entry>/records.json file to an existing landed_test.go row and assert it appears in the listing."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/loomcli/wiring.go:1014
    summary: No test fails if the row gate fixer records are wired back into the scratch directory, which is the move that keeps fixer episodes past the worktree.
    fix: "Pin the wired location. Add a function `gateFixerRecordsDir(l *lymcwd.Location) string` in internal/loomcli/gatefixer.go that returns filepath.Join(l.AnchorPath(), shedrun.KeptGateFixerDirRel()), and call it at wiring.go:1014. Then add an assertion in internal/loomcli/gatefixer_test.go that it returns <anchor>/_lym/kept/gatefix for a Location built the way the package's other tests build one. Unverified: which existing loomcli test helper builds a Location. If none does, assert the path through the landing index row's keptRecordPaths instead, after seeding a file under _lym/kept/gatefix."
  - id: F5
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/reportcli/fixers.go:1
    summary: The board entry asks that both lym gate report and lym report show fixer time, hand-backs and timeouts. The diff extends only lym report, and the record holds no entry that settles the narrowing.
    fix: "Two choices for the run's parent. (a) Accept the narrowing: the records live in the archived run records, which the Idea allows, and the machine-local gate run records the gate report reads hold no fixer episode. (b) Build the missing half by extending lym gate report to read the kept gate fixer records of this machine's runs. Leave the code as it stands until the parent rules."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/reportengine/fixers.go#FixerTally.add
    summary: The tally counts the passed and handed-back verdicts but drops pending and terminal ones. A fixer after which the gate ended the run never shows in the report.
    fix: "Add Pending and Terminal int fields, with json keys pending and terminal, to FixerTally in internal/reportengine/fixers.go. Count gatefixer.VerdictPending and gatefixer.VerdictTerminal in add, and sum both in merge. Add both columns to fixerTallyHeader and fixerTallyColumns in fixersmarkdown.go. Give one record in TestComputeFixers a terminal verdict and update wantRuns and wantTotal to match."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/reportengine/fixersmarkdown.go:31
    summary: The rendered with-a-fixer figure prints len(report.Runs), which counts run-and-row entries, so a run with fixers on two rows counts twice.
    fix: "In RenderFixerMarkdown, count the distinct run.Tag values in report.Runs and print that count as the \"with a fixer\" figure, in place of len(report.Runs)."
  - id: F8
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatefixer/rowgate.go#waitThenRun
    summary: An interrupted fixer that an entry without the fixer leaves live keeps no end time. When the named entry later waits on it again, its EndedAt is stamped with that later poll's time, which overstates the fixer's time.
    fix: "In waitThenRun's interrupted-and-not-replace branch, record the end time without making the record terminal. Add a rowStore method that sets EndedAt on the record of the guid only when EndedAt is still empty, leaving Status as it is, and call it with outcome.endedAt before markKnown. markTerminal already keeps a stored end time when the outcome carries none. Unverified: whether a later Await over the same strand can return an earlier time. It cannot on a monotonic clock, so a stored end time is never overwritten by a later one."
  - id: F9
    severity: LOW
    class: consistency
    origin: lens:code-tests
    location: internal/gatefixer/rowstore_test.go:403
    summary: Two new assertions duplicate coverage held elsewhere. VisitDirName's name is pinned by TestRowVisitDir, and ParseRecords' broken-JSON refusal is pinned by TestComputeFixers' decode finding.
    fix: "In internal/gatefixer/rowstore_test.go, delete the VisitDirName(\"Darn-Write\", 3, 1) assertion at lines 403-405, which TestRowVisitDir in internal/loomcli/gatefixer_test.go:93 covers. Also delete the ParseRecords broken-JSON assertion at lines 432-434, which TestComputeFixers covers at internal/reportengine/fixers_test.go:329. Rename the remaining subtests to match what they still assert."
  - id: F10
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:333
    summary: The internal/reportengine tree line still lists only the convergence, timing, cost, raddle and replies figures, while the reportcli line above it now names the fixers report.
    fix: "In docs/overview.md:333, add to the reportengine line's parenthesised list, before its closing parenthesis: \", and each archived run's per-row tally of its gate fixers' outcomes and time, read from the kept gate fixer records\"."
---

### [MEDIUM] The fixer body forbids writing under `_lym`, where its reply now lives

**Location:** `contracts/stencils/gatefix/gatefix-body-darn.md:20`, and `contracts/stencils/gatefix/gatefix-body-card.md:30`.

**Issue:** `gatefix-frame-cold.md:37` makes the fixer's last action writing its reply to `{{.reply_path}}`.
`rowStore.replyPath` puts that file in the visit directory, and `wiring.go:1014` now puts the visit directory under `_lym/kept/gatefix`.
The darn and card bodies still say "Change source only, never a path under `_lym`."
Before this change the reply lived under `.lym/`, so the two rules did not meet.
A fixer that obeys the body writes no reply and ends `asking`, and the gate hands the writer a dead note instead of the fixer's reply.
No guard enforces the ban, so the outcome depends on how the model weighs the two instructions.

### [MEDIUM] A live fixer from before the move is orphaned on an upgrade

**Location:** `internal/loomcli/gatefixer.go#rowVisitDir`

**Issue:** `rowVisitDir` resolves only the new kept root.
A record a pre-change binary left live under `.lym/shed/<run>/gatefix/<visit>/` is neither waited on (`liveRecord`, `rowgate.go:194`) nor reported expired (`expired`, `rowgate.go:349`).
A driver that restarts onto the new binary mid-visit spawns a second fixer, with a fresh budget, while the old strand may still edit the tree.
The old record is never marked terminal and never archived.
This answers the focus question: an old record is neither read nor refused cleanly.

### [MEDIUM] `report landed` does not list the archived gate fixer files

**Location:** `internal/reportengine/landed.go#keptRecordsAtTag`

**Issue:** The listing walks the kept directory's files and one level of subdirectories (`landed.go:156-178`).
The new files sit at `_lym/kept/gatefix/<visit>/<entry>/`, two levels further down, so the listing shows none of them.
The index row names `_lym/kept/gatefix` among the kept records (`landingindexrow.go:91`), and the function's doc says that files in its subdirectories are included.

### [MEDIUM] No test pins the records' kept location

**Location:** `internal/loomcli/wiring.go:1014`

**Issue:** Moving the records into the kept directory is the change that stops fixer episodes from being lost with the worktree.
`TestRowVisitDir` takes `fixerRecordsDir` as an input (`gatefixer_test.go:50`), so wiring the scratch directory back in would fail no test.

### [MEDIUM] `lym gate report` is not extended, and the record does not settle the narrowing

**Location:** `internal/reportcli/fixers.go:1`

**Issue:** The board entry's Idea reads "so `lym gate report` and `lym report` can show fixer time, hand-backs and timeouts".
The change description says the gate report "is therefore not extended", because its records are machine-local and pruned.
The reasoning is plausible, since the Idea lets the writer choose the archived records, but it is the writer's own call.
The record has no `Added after Discussion` entry for it, so the ruling is the parent's.

### [LOW] Pending and terminal verdicts are not tallied

**Location:** `internal/reportengine/fixers.go#FixerTally.add`

**Issue:** The record stores four verdicts, but the tally counts only `passed` and `handed-back`.
A fixer after which the gate ended the run is invisible, and Passed plus HandedBack falls short of the episodes that ended without the reader being told why.

### [LOW] "with a fixer" counts run-and-row entries, not runs

**Location:** `internal/reportengine/fixersmarkdown.go:31`

**Issue:** `len(report.Runs)` holds one entry per run and row.
The test world's `fixed` tag yields two entries for one run, so the rendered figure would read 2.

### [LOW] An interrupted fixer left live loses its true end time

**Location:** `internal/gatefixer/rowgate.go#waitThenRun`

**Issue:** When an entry without the fixer fails over an interrupted fixer, the record stays live and no end time is stored (`rowgate.go:257-260`).
The named entry's later wait re-classifies the gone strand and stamps `EndedAt` at that later poll (`await.go:111-116`).
The summed fixer time is overstated by the gap, and a run archived in between counts the episode as running.

### [LOW] Two new test assertions duplicate existing coverage

**Location:** `internal/gatefixer/rowstore_test.go:403`

**Issue:** `TestRowVisitDir` already pins the visit directory's name through `VisitDirName` (`internal/loomcli/gatefixer_test.go:93`).
`TestComputeFixers` already pins the decode failure of a broken records file (`internal/reportengine/fixers_test.go:329`).

### [LOW] The overview's reportengine line omits the fixers report

**Location:** `docs/overview.md:333`

**Issue:** The diff extends the reportcli tree line and the module bullet with `lym report fixers`, but leaves the reportengine kernel's description listing only the earlier reports.

## Rejected

- The code-tests lens proposed moving the `VisitRow` corner names into `TestComputeFixers` and dropping the helper table. Rejected: `VisitRow` is exported pure code, and the repository's testing rules let a cheap test cover a behaviour's corners. The table's corner rows (`x`, empty and missing-row counters) are covered nowhere else.
- The code-tests lens flagged the `fixers` refusal rows in `reportcli/cli_test.go`. Rejected: they are rows in the shared broad table, the form the test-economy rule asks for, and they pin that the verb validates its own flags.
- Merge danger, from the handler's own review: the door is `one-way`, which is right for a record format and archive contents other binaries read. The blast radius `gatefixer` names the module that breaks if the change is wrong, F1 and F2 included. No finding.
- Names of the tooling: README.md, docs/overview.md, PATTERN.md and the pattern file name `lym`, but this repository is `lym`'s own subject. No finding.
- Declared PATTERN changes: this round's directive declares none. The PATTERN.md and pattern/PATTERN-run-records.md edits match the new record location and writer. No finding.
