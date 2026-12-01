---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/adoptcli/foreground.go:129
    summary: "A refused account resolution in the adopt's pair loop names `start the worktree's run` as the way forward, but the adopt stopped with its hold standing and before takeover, catch-up, check and dobby start, so only a re-run of `lym adopt` leads out."
    fix: "In runForeground's pair loop, change the stopWith way forward from \"fix what the refusal names, then start the worktree's run\" to \"fix what the refusal names, then re-run `\"+rerun+\"`\", matching the takeOverRuns site at foreground.go:334. The re-run finds the pair local and goes on, and the worktree's first launch resolves its row."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/battencli/wire.go:1221
    summary: "A new worktree can keep a stale account row of its slug. The old row is dropped only inside resolveAccount(..., false), after top.Add, refuseHeldMember and reconcileTaskPair. A refusal or crash between Add and that call leaves a complete pair, and the resume's keepRow=true branch (wire.go:1172) keeps any usable stale row unchecked (claudeengine/accountrow.go:98-99), against D5's fresh row over a row the slug still holds. No test pins the drop either."
    fix: "Drop the slug's row before top.Add on the fresh path (the branch reached with present false). In internal/battencli/accountpick.go, add a function that builds shuttleengine.Worktree{Name: slug, Kind: shuttleengine.WorktreeTask, AccountDir: fabriclayout.ClaudeAccountsDir(prime.HubPath)} and calls DropAccount on shuttleengines.AccountKeeper(fabricengine.ConfigDirs(prime), worktree), as pairteardown.dropAccountRow does; no pair exists yet, so NamedWorktree cannot be used. Wire it through a battenCLI seam field beside resolveAccount and call it in CreateWorktree right before top.Add, returning its error. Then the resume over a complete pair finds no stale row and resolves from the entry. Add a row to TestResolveWorktreeAccount_WritesOrRefusesTheRow: plant a stale usable row for a slug, make the fresh resolution refuse (an entry account the hub does not register), then fix the entry and create again; assert that the row is the one resolved from the current value and not the planted one. Unverified: that the wire-level test's recording seam can count the new drop call alongside resolveAccount."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/adoptcli/adopt_test.go:157
    summary: "No test reaches the adopt's new refusal when ResolveAccount fails. The fake always returns nil, so neither the pairs-site stop (foreground.go:128-130) nor the takeover-site stop before TakeOver (foreground.go:333-335) is pinned, though D5's refusals must name their way forward and be reached by a test."
    fix: "Give the adopt test world a per-slug resolution error, such as a resolveErr map[string]error that the ResolveAccount fake returns. Add rows to the adopt test table: one where the pairs-loop resolution refuses, asserting the error names the refusal and the re-run of `lym adopt` (after F1) and that no takeover ran; one where a moved run's resolution refuses, asserting the stop names the re-run and that w.order holds no takeover entry for that slug."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/pairteardown/teardown.go#dropAccountRow
    summary: "The teardown's drop of the removed pair's account row (D5) has no test; no pairteardown test names DropAccount, dropAccountRow or ClaudeAccountsDir."
    fix: "Add a test that pins RemovePair dropping the row. Write an account file under fabriclayout.ClaudeAccountsDir(hub) holding a row for the slug and one for another slug, run a successful RemovePair over a pair from the package's existing hubforge-based teardown tests, and assert the slug's row is gone while the other row stays. Unverified: which existing pairteardown test fixture runs a real RemovePair at the lowest tier; pick that one."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/boardcli/accountlisting.go#resolveListedAccount
    summary: "How the --text listing decides an entry's account cell has no test. Nothing pins the inherited mark (source != 0), the row account shown only when it differs or the row says auto, a non-task showing no row account, the root mapping to the prime, or an absent beam becoming UnresolvedBeam. TestListedAccount_Text pins only the text of hand-built structs."
    fix: "Add a test over a hubforge hub that calls listedAccountCells (in package boardcli) with a board holding a plain project with account auto, a task under it with a worktree here whose row in the account file is {value auto, account 1}, a task with its own account 2 whose row is {value 1, account 1}, and the root row. Assert the exact cells, for example `account auto (inherited), runs on 1`, `account 2, runs on 1`, and the root's own or template cell."
  - id: F6
    severity: MEDIUM
    class: design
    origin: lens:code-affected-set
    location: internal/beamcli/dobbydeps.go:509
    summary: "The dobby's LandNotice and RunWatch.Level seams call hubgeom.TaskSettingChain(prime, slug), which now reads board.json on every call. The dobby calls both per run on every tick (dobbyengine/landnotice.go:75-83, runwatch.go:160-163), so a tick reads the board up to twice per run beside DobbyTasks' own read. The board entry takes dobby-tick-judges-all-runs' one board read per tick, and only planAheadReader was moved onto TaskSettingChainFromBoard."
    fix: "Build these two seams' chains from a board reading the tick already holds, through hubgeom.TaskSettingChainFromBoard. One way: in beamcli/dobbydeps.go keep the entries DobbyTasks reads for the tick, for example by having the Tasks seam store the []boardengine.Task it read in a variable the LandNotice and RunWatch.Level closures read, and build each chain with TaskSettingChainFromBoard(prime, tasks, slug). Unverified: that DobbyTasks runs before readLandNoticeRequests and watchRun within each tick; if it does not, read the board once at the tick's start instead."
  - id: F7
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/boardengine/render.go#runFieldLines
    summary: "D11 asks for the README's account column holding each task's, note's and plain project's own value. The diff renders a task's or note's own value as an `account:` bullet inside its entry cell and a plain project's in its facts line; only the Settings table gains an Account column. No Pattern-Departure trailer explains the different shape."
    fix: "site not found — the function that builds the README's entry table header and rows, which calls entryCell, afterCell and queueCell. Add an Account column to that table holding the entry's own Account (empty when unset), and drop the account line from runFieldLines. Show a plain project's own value in the same column where projects have rows, keeping the facts line only where a project has no row. Update TestRenderToDisk_ShowsTheAccounts's TaskOwnAccountLine row to assert the column cell, and update the boardengine/doc.go and docs/reference/claude-accounts.md lines that describe the `account:` line."
  - id: F8
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:102
    summary: "The Merge danger blast radius `board` names less than the diff can break. A wrong change also stops every run's Worktree-Create row and `lym adopt` on an account refusal, and changes the per-task settings (autonomy, pull_request, window placement, run_watch, land_notice) every run reads."
    fix: "Change the line to `**Blast radius:** runs`."
  - id: F9
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/hubgeom/beammodes.go:126
    summary: "When the chain does not build, readTaskSettings marks Autonomy, PullRequest and WindowPlacement unread but leaves the new Account as a zero SettingValue, so the README's Account cell renders an empty italic default (boardengine/beammodes.go:311) instead of not read. This path is more reachable now that the chain reads the board."
    fix: "Add `Account: unread` to the BeamMode literal returned in readTaskSettings' error branch."
  - id: F10
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/tasksetting.go:107
    summary: "AccountBeamAbsentError always offers `set account on the board entry of <head> with lym board upsert`. When the chain's head is a beam, such as a nested beam whose parent beam's worktree is elsewhere, the board refuses that way forward (checkProjectFields refuses an account on a beam project, task.go:386-387)."
    fix: "Record in AccountBeamAbsentError whether the head is a board entry (chain.Places[0].Entry) and, when it is not, name the head's own beam.yaml as the first way forward: `lym config beam --set account=<value>` in that worktree. Keep the make-the-worktree way forward. Add a row to TestLookupAccount's absent-beam subtest with a beam head that asserts the beam.yaml way forward."
  - id: F11
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: internal/adoptcli/foreground.go:328
    summary: "The added entry says the machine that takes a worktree over resolves its account afresh. takeOverRuns resolves only when it adds the pair; with the pair already local it calls TakeOver with no resolution, and the launch's rowAtLaunch keeps a usable task row it finds (claudeengine/accountrow.go:100-101), so a row this machine still holds is not resolved afresh."
    fix: "In takeOverRuns, call deps.ResolveAccount(run.Slug) for every run it takes over, not only inside the `!deps.LocalPair(run.Slug)` branch, keeping the same stop on refusal. ResolveWorktreeAccount with keepRow false drops and re-resolves the row. Extend adopt_test's takeover rows to assert a resolution is recorded for a moved run whose pair was already local."
  - id: F12
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: docs/reference/claude-accounts.md:39
    summary: "D12's criterion asks that docs/reference/claude-accounts.md mention neither weights nor pins, but the rewritten doc keeps the paragraph naming the retired `claude.account_pins` key and `--unset account_pins`."
    fix: "Drop the retired-keys paragraph (the three lines from `The retired keys` to the `--unset` example). The warning lym logs already names the exact --unset command, so the doc need not name the pin key."
  - id: F13
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/loomcli/landingdeps.go:708
    summary: "Comments and docs still describe the per-task lookup as the worktree-parent chain at loomcli/landingdeps.go:708-709, landingshed/deps.go:532, beamcli/deps.go:416 and docs/overview.md:1426."
    fix: "Reword each of those lines to say the lookup runs up the board's project chain from the run's entry to the prime, the run's own worktree files and entry values first. Drop the nearest-parent-worktree wording."
  - id: F14
    severity: LOW
    class: consistency
    origin: lens:code-tests
    location: internal/boardcli/projectsettings_test.go:236
    summary: "D2's criterion asks for a tier0 boardcli test that a plain project's run_settings take a per-task key and refuse any other. The step runs inside the tier1 TestCLI fixture, and no tier0 test covers checkProjectRunSettings."
    fix: "Add a tier0 table-driven test in internal/boardengine that drives normalizeTask through the package's exported write or decode path on a plain project. Use a row with beam.autonomy accepted and rows refusing beam.max_runs, another module and beam.account, each asserting the project slug, the offending key and the per-task key list. Keep the boardcli step for the upsert path."
  - id: F15
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/hubgeom/beammodes.go:196
    summary: "readBeamSetting's new branch, where a beam.account read that reaches a beam not on this machine is marked unread, has no test; TestBeamModes expects only the template default for Account."
    fix: "Add a case to the BeamModes integration test with a beam whose parent beam's worktree is absent on this machine, asserting the beam's Account is SettingValue{Unread: true} while its Autonomy still reads."
  - id: F16
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-config-layers.md:3
    summary: "The background's summary line now differs from the declared and landed PATTERN.md entry text in its opening and wording."
    fix: "Replace line 3 with the PATTERN.md entry text: \"Changing config: layers only via `configengine`; a hub base file holds only tuned units; a meaning change ships a reinterpretation, a key move a move table, both run by `hubreconcile`; a per-task setting is read only by `dobbyengine`'s one lookup up the board's project chain.\""
---

### [MEDIUM] Adopt's pair-loop refusal names a way forward that does not lead out

**Location:** internal/adoptcli/foreground.go:129

**Issue:** The stop says to start the worktree's run.
The adopt has stopped before takeover, catch-up, check and dobby start, with its hold standing over the hub.
Only a re-run of `lym adopt` releases the hold, and that re-run skips the resolution for the now-local pair.

### [MEDIUM] A new worktree can keep its slug's stale account row

**Location:** internal/battencli/wire.go:1221

**Issue:** The stale row is dropped only inside the fresh resolution after Add.
A refusal from refuseHeldMember or reconcileTaskPair, or a crash, sends the resume through the keep-row branch.
That branch keeps the old usable row unchecked.

### [MEDIUM] No test reaches the adopt's account refusal

**Location:** internal/adoptcli/adopt_test.go:157

**Issue:** The ResolveAccount fake always succeeds, so neither stop site is pinned.

### [MEDIUM] The teardown's account-row drop is untested

**Location:** internal/pairteardown/teardown.go#dropAccountRow

**Issue:** D5's teardown drop has no test.

### [MEDIUM] The listing's account decision is untested

**Location:** internal/boardcli/accountlisting.go#resolveListedAccount

**Issue:** Only the cell text is pinned, not the logic that fills it.

### [MEDIUM] The dobby reads the board per run per tick for land_notice and run_watch

**Location:** internal/beamcli/dobbydeps.go:509

**Issue:** TaskSettingChain now reads the board each call, and these seams run per run on every tick.

### [MEDIUM] The README shows an entry's own account as a cell line, not the account column D11 asks for

**Location:** internal/boardengine/render.go#runFieldLines

**Issue:** D11 asks for an account column with each task's, note's and plain project's own value.
The diff puts a bullet in the entry cell and the project's facts line.

### [MEDIUM] Blast radius undersells what the diff can break

**Location:** _lym/landing/summary.md:102

**Issue:** `board` leaves out run creation, adopt and every run's per-task settings.

### [LOW] An unread chain leaves the Account cell as a zero value

**Location:** internal/hubgeom/beammodes.go:126

**Issue:** The error-branch literal misses the new Account field.

### [LOW] The absent-beam error offers a refused way forward for a beam head

**Location:** internal/dobbyengine/tasksetting.go:107

**Issue:** A beam project cannot carry an account field.

### [LOW] A takeover with a local pair is not re-resolved

**Location:** internal/adoptcli/foreground.go:328

**Issue:** The added takeover entry asks for afresh resolution, which runs only when the pair is added.

### [LOW] The account doc still names the pin key

**Location:** docs/reference/claude-accounts.md:39

**Issue:** D12's criterion asks that the doc name no pins.

### [LOW] Stale worktree-parent chain wording outside the diff

**Location:** internal/loomcli/landingdeps.go:708

**Issue:** Comments and the overview doc describe the old chain.

### [LOW] The plain project run_settings test runs at tier1, not tier0

**Location:** internal/boardcli/projectsettings_test.go:236

**Issue:** The criterion names a tier0 test.

### [LOW] readBeamSetting's absent-beam branch is untested

**Location:** internal/hubgeom/beammodes.go:196

**Issue:** No case reaches the unread mark for a beam.account stop.

### [NIT] The background summary line drifts from the PATTERN.md entry

**Location:** pattern/PATTERN-config-layers.md:3

**Issue:** The two texts of one entry differ.

## Rejected

- code-correctness F3 (a beam flip keeps a plain project's run_settings): `ownerset.go:255` calls `refuseBeamFlagOverEntrySettings` before any flip. Its doc at `ownerset.go:123` says a project holding an account or run settings is refused, so the flip never stores them.
- The Merge danger door `one-way` holds. A plain project's run_settings now stored on the board are refused by an older binary's normalizeTask, so this is a board format another binary reads.
- The added entries "Accounts are registered per hub", "Every session shows the account line" and "Old account keys read as absent with a warning" need nothing from this diff. The tree at the review base already holds them (code-scope's base reads).

## Focus departures

- "boardcli/accountlisting.go and boardengine/listedaccount.go: … whether resolving per entry has side effects or costs a read-only listing should not have." I did not read the Claude engine's constructor, which shuttleengines.AccountKeeper runs per listed task. I also did not read hubgeom.IsPrime or pairIsBeam, which EngineWorktree runs per task. So the per-entry cost and the absence of writes on that path are unverified beyond HeldAccount itself, which only reads.
