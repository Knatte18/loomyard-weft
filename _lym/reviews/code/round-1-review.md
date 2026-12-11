---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/tenting/tenting.go#DeclaredPlaceholders
    summary: DeclaredPlaceholders lost its one production caller, ForAgent, and is now unreachable from every main package, which breaks PATTERN-test-only-code; PATTERN-sole-parsers' background names this dead function as a parser
    fix: "Delete `DeclaredPlaceholders` and its doc comment from internal/tenting/tenting.go. Give `readGrantsSections` a doc comment that stands alone, so it no longer leans on the deleted function's wording. In pattern/PATTERN-sole-parsers.md, change the grants-file entry's parser list from `DeclaredPlaceholders` and `ForAgent` to `ForAgent` alone, or to `ForAgent`, through `readGrantsSections`. No Go file other than tenting.go calls `DeclaredPlaceholders`: a grep of internal/, cmd/ and the whole repository finds only its definition and the test row name `SetsTheDeclaredPlaceholdersAlone` in tenting_test.go, which is a string and needs no change."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/reedengine/lifecycle.go:845
    summary: One ScopeRequired strand whose pane scope fails now aborts the whole resume loop, so every strand after it goes unrevived, untented ones included; before the change a failed cap never failed a launch
    fix: "Add an exported sentinel to reedengine, for example `ErrPaneScopeRequired`, with a doc comment. Wrap it in the error `settleUncappedPaneLocked` returns (internal/reedengine/panememory.go), beside the cause. In the resume loop at internal/reedengine/lifecycle.go:845, when `launchRevivedLocked`'s error matches it under `errors.Is`, log the refusal at Warn with the strand's guid and name, skip that strand and go on with the rest. Return the refusals joined (`errors.Join`) after the loop and the final `reconcileApplyPersistLocked`, so the caller still sees them. Leave every other launch error aborting as it does now. Add a row or assertion to an existing resume test pinning that a strand after a refused one still launches. Unverified: how the resume's callers report a non-nil error after a partly successful resume; read `Revive` and the callers of the function that holds this loop before choosing between a joined error and a Warn alone."
  - id: F3
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/shuttleengine/tenter.go#reviveLine
    summary: A revived start is tented again under the current policy, but reed keeps the ScopeRequired mark from the strand's last launch, so a strand launched before the policy gained git_check revives under git_check and still launches uncapped when its scope fails, which is the start the Goal says to refuse
    fix: "Carry the mark through the revival rewrite. In internal/shuttleengine/tenter.go, have `reviveLine` also return `confinement.GitCheck` for a `revivalTented` outcome, and false otherwise. Have `RevivalWrap` return it with the line. In internal/reedengine/lock.go, change the `SetRevival` rewrite's signature to `func(strandGUID, line string) (string, bool, error)`, and make `revivalCmd` and `launchRevivedLocked` set `strand.ScopeRequired` from the returned mark before `launchStrandLocked` runs. Keep the stored mark when no rewrite is installed. Update the three `SetRevival` call sites (internal/battencli/wire.go:1376, internal/reedcli/cli.go:139, internal/areacli/inside.go:273), the doc comments of `SetRevival` and `Strand.ScopeRequired`, and the summary's design-decision bullet that states the gap. Add a row to an existing revival test asserting the mark follows the current policy."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/reedengine/doc.go:81
    summary: The new ScopeRequired sentence sits before 'Such a pane runs on a host whose user manager holds no memory controller', so 'Such a pane' now refers to the refused pane instead of the uncapped one
    fix: "In internal/reedengine/doc.go, move the line `// A strand marked ScopeRequired (in backticks) never launches uncapped: its launch is refused and the fresh pane killed.` so it follows the line that opens `// On a host whose environment names no user bus`, which ends that paragraph."
  - id: F5
    severity: LOW
    class: design
    origin: handler
    location: internal/reedengine/panememory_test.go#TestLaunchStrandLocked_AScopeRequiredPaneThatCannotBeCappedIsRefused
    summary: The new refusal test repeats the setup, fixture and inputs of TestLaunchStrandLocked_APaneThatCannotBeCappedStillLaunches, whose table could hold its cases as rows
    fix: "Merge the new test into `TestLaunchStrandLocked_APaneThatCannotBeCappedStillLaunches` in internal/reedengine/panememory_test.go. Add a `scopeRequired bool` field to its table, and add two rows that set it: `TheShellPidCannotBeRead` and `TheUserManagerCannotCapThePane`, the second with `emptyPath` set. For those rows, build the strand with `ScopeRequired: true` and assert the refusal error, a single `kill-pane`, no `send-keys` and an empty `PaneID`, in place of the no-cap log and send-keys assertions. Rename the merged test so its name covers both outcomes, then delete the separate test and update the file header."
---

Every lens's finding was judged against the decision record's Goal, with the same skepticism as my own.
The record has no Rulings section and no `Added after Discussion` entries, so the Goal's three Idea points are the whole measuring stick.

### [BLOCKING] DeclaredPlaceholders is left with no caller

**Location:** `internal/tenting/tenting.go#DeclaredPlaceholders`

**Issue:** At the merge base, `ForAgent` was `DeclaredPlaceholders`' only production caller (`tenting.go:421` at c6d2abb).
The diff routes `ForAgent` through the new `readGrantsSections` (`tenting.go:426`) and keeps `DeclaredPlaceholders` as a wrapper that nothing calls, not even a test.
`PATTERN-test-only-code` requires every function in a production file to be reachable from a `main` package, and its guard has no allowlist entry for this one.
The guard runs only in upkeep, so this task's gate could not catch it.
The edited `PATTERN-sole-parsers` background at line 31 also names this dead function as the grants file's parser.

### [MEDIUM] A refused strand stops the resume of every strand after it

**Location:** `internal/reedengine/lifecycle.go:845`

**Issue:** The resume loop returns on the first launch error.
Before the diff, a failed scope start never failed a launch.
Now it fails one for a `ScopeRequired` strand, and a scope start usually fails for the whole host: no memory controller, or the user manager down after a reboot.
So one marked strand leaves every later strand unrevived, untented ones such as the status and runs strands included.
The Goal asks for the marked start to be refused, not for unrelated strands to be held back.

### [MEDIUM] The revival path keeps a stale scope mark

**Location:** `internal/shuttleengine/tenter.go#reviveLine`

**Issue:** `reviveLine` re-resolves the confinement from the current policy at `tenter.go:400` and tents the revived line under it.
It returns only the line and drops `confinement.GitCheck`.
reed then launches with `Strand.ScopeRequired` from the strand's latest launch (`lock.go:95-118`, `lifecycle.go:845`, `strand.go:646`).
Take a strand launched before the policy gained `git_check`.
After a resume or an if-absent reopen, it is a tented start that carries `git_check`, and it still launches uncapped when its scope does not start.
The Goal's second Idea point says to refuse exactly that start.
The reverse also holds: a strand whose policy has since dropped `git_check` is still refused.
The change description lists this as a design decision, but that is the writer's claim, and no ruling backs it.

### [LOW] reed's doc paragraph now misreferences "Such a pane"

**Location:** `internal/reedengine/doc.go:81`

**Issue:** The inserted refusal sentence splits "A pane the cap cannot reach launches uncapped" from its follow-up "Such a pane runs on a host whose user manager holds no memory controller, or on Windows."
The follow-up now reads as describing the refused pane.

### [LOW] The refusal test duplicates the uncapped-launch test's table

**Location:** `internal/reedengine/panememory_test.go#TestLaunchStrandLocked_AScopeRequiredPaneThatCannotBeCappedIsRefused`

**Issue:** The new test reuses the same engine, fake, `#{pane_pid}` answers, environment variables and launch call as `TestLaunchStrandLocked_APaneThatCannotBeCappedStillLaunches`.
It differs only in the strand's mark and its assertions.
The repository keeps few broad tests, so these cases belong as rows of the existing table.

## Rejected

- code-correctness finding 2 (a failed `kill-pane` leaves an untracked bare pane): nothing has been typed into the pane, the failure is logged at Warn, and the outcome harms no record or run state; the existing launch error paths after pane creation leave a pane the same way.
- Focus check on nested starts: no code path marks a launch except `launchWithTenter` from the policy's own `git_check` section, so nested starts stay unmarked, as the Goal asks. No finding.
- Focus check on non-Linux builds: the Windows `capScopePlatform` takes the new `bool` and returns the same error. No finding.
- Focus check on other scope users: run, attach and supervisor scopes pass `delegate=false`; only pane scopes, through both `capProcessMemoryPlatform` and the area supervisor's `KindPane` branch, are delegated. No finding.
- Merge danger `two-way` with blast radius `reed`: the new `scopeRequired` strand key is omitempty and decodes as absent in an older binary, nothing pushes outward, and the refusal changes only pane launches. No finding.
