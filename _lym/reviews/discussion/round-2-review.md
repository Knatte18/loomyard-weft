---
verdict: APPROVED
findings:
  - id: R2-F1
    severity: MEDIUM
    class: design
    origin: lens:existing-paths
    carries: F5
    location: _lym/discussion/decision-record.md:89
    summary: "D5's rule that a tent setting replaces a session setting of the same name has no enforcing site, and an existing path breaks it. `hubgeom.sessionEnv` merges the row's session settings into `hubgeom.EnvEntries`, and the tented rename-check code run passes them to `LineWithEnv` as `NAME=\"$NAME\"` words written after `Confinement.Env`, so the session value (such as `npm_config_cache=~/.npm/agent-sessions`) wins inside the tent. The rationale at :105 says code runs never read the session settings, which is false. The record also never names the route a tent setting takes into the tent (`Confinement.Env` inside the line, or tenter's `env.keep`), so D2's way forward at :61 and D5's `env.keep` sentence at :88 cannot be checked against it."
    fix: "In D5 (decision-record.md:88-89), name the route: tent settings are set inside the confinement through `Confinement.Env`. Name the precedence site: a tented start drops from the env list it passes to `LineWithEnv` every name a tent setting sets. In the rationale at :105, replace `reaches the code runs that never read the session settings` with `reaches every tented code run, the ones that also read the session settings through hubgeom's env entries included`. Then settle `env.keep`. If the nested start's lym sets the tent settings again itself (D2), the `env.keep` entries are not needed. In that case drop the `env.keep` sentence at :88, the `env.keep` clause of the PATTERN-language-table Constraint, the `env.keep` part of D1's list at :48 and the D5 criterion at :259. If they stay, D2's Bound at :61 names the `env.keep` entry and the tenter fixture release beside the tent-block entry. Verified: `internal/hubgeom/hubgeom.go:178`, `internal/languageconfig/renamecheck.go:70`, `internal/tenting/paneline.go:41-66`."
  - id: R2-F2
    severity: MEDIUM
    class: design
    origin: lens:walkthrough
    carries: F9
    location: _lym/discussion/decision-record.md:193
    summary: "D13's Bound at :196 says a hub not yet re-approved has its runs halt until the operator acts. But D13 puts the old-copy refusal in the start's resolution (`forAgent`), and D4 puts its link and outside-value refusal there too (:67). An error from there reaches the callers of `tentConfinement` in `internal/shuttleengine/tenter.go` and is wrapped with no `RefusalOperatorApproval` mark. Only `refusedStart` and `tenterreach.go:190` add that mark, and the shed driver halts for the operator only on it (`internal/sheddriver/driverules.go:357`). At the deploy, every tented run of every hub falls to the tackler or to hand-back instead of halting."
    fix: "In D13 (decision-record.md:193) and D4 (:67), state that the resolution's refusal of an old copy, and of a link or outside cache value, carries the operator-approval mark. Name the site: `forAgent` returns those refusals as an error matching a sentinel of `internal/tenting`. Where `codeRunConfinement`, `reviveLine` and `checkTenterStart` in `internal/shuttleengine/tenter.go` wrap a `tentConfinement` error matching it, they wrap it with `shedengine.MarkRefusal(shedengine.RefusalOperatorApproval, …)`. Extend the D13 criterion at :270 with a row beside `ARefusedStartStartsNoSession` in `TestRunner_StartsSessionsInTenter`, tier 0, whose `wantRefusal` is `shedengine.RefusalOperatorApproval` for an old copy. Unverified: that `TestRunner_StartsSessionsInTenter`'s fixture can stage a grants file without `agent_cache` (its `grants` field was not read)."
  - id: R2-F3
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    carries: F7
    location: _lym/discussion/decision-record.md:74
    summary: "D4's Bound names planted build-cache entries but states consequences only for tool config files. A session can plant a Go test-result entry in its hub's `GOCACHE`. The hub's gate tier runs are host-started tented code runs, which take `GOCACHE` from the per-hub cache under D5. Their `GOFLAGS` carry no `-count=1` (`_bolt/_lym/config/gate.yaml:9,20,33`), so such a run can report a pass that the run's own code does not earn, and one run's session can make another run's gate land wrong code. Today's machine-wide agent cache has the same exposure; D4 narrows it to one hub but does not state it."
    fix: "In D4's Bound (decision-record.md:74-76), add after the tool-config sentence: `A session can also plant a Go test-result entry that a later go test of the same hub, a gate's tier run included, reports as a pass, so one run's session can make another run's gate pass code whose tests fail.` If the writer judges that unacceptable, add a Decision instead that gives host-started gate tier runs a Go cache no session writes, or `-count=1`, and drop the sentence. Unverified: whether every hub's gate tiers run Go tests through the tented code-run path. `internal/gaterun/child_unix.go:40` wraps the tier command in `LineWithEnv`, but the confiner's source was not traced."
  - id: R2-F4
    severity: MEDIUM
    class: design
    origin: handler
    carries: F3
    location: _lym/discussion/decision-record.md:113
    summary: "D6 has `sessionPath` compute lym's own resolved `PATH` and write it into the pane line in place of `\"$PATH\"`. `sessionPath` also serves the revival line (`reviveLine`, `internal/shuttleengine/tenter.go:567`), so a revived session now takes the `PATH` of whichever lym process revives it. The existing `TestTentAccount` row `ARevivalTakesNothingFromTheStartingProcesssPath` (`internal/shuttleengine/tenter_test.go:795`) pins the opposite on purpose. The record neither says which `PATH` a revival takes nor reconciles that rule."
    fix: "In D6 (decision-record.md:111-113), state what a revival's line gets. Choose one. (a) The reviving process's resolved `PATH`: add to D6's Bound that a revival from a lym process whose `PATH` lacks a toolchain starts the session without it, and replace the row `ARevivalTakesNothingFromTheStartingProcesssPath` in the D6 criterion. (b) The pane shell's `\"$PATH\"` as today, with `sessionPath`'s resolved value used for a launch alone: add to D6's Bound that a revived session reaches fnm's Node only once a later launch rebuilds its line. Unverified: which processes call `RevivalWrap` and `RevivalWrapRequiringTenter` (`internal/shuttleengine/tenter.go:358`, `:366`), and so which `PATH` a revival would carry."
  - id: R2-F5
    severity: MEDIUM
    class: design
    origin: handler
    carries: F2
    location: _lym/discussion/decision-record.md:260
    summary: "The fixed criteria still break the test-economy rule. D6 asks for the same corners (a link resolved, an entry that resolves nowhere dropped, the shim first) in three tests, `TestCodeRunConfinement`, `TestRunner_StartsSessionsInTenter` and `TestConfinement_Line`. Yet `TestTentAccount` in `internal/shuttleengine/tenter_test.go` is already the one table over the `PATH` a session, a revival and a code run get. D2 admits a new test, but `TestAgentPolicy_CodeATaskSessionStartsWritesTheWorktreeAndNotTheAccount` in `agentpolicy_hub_linux_test.go` already runs code in a start nested in a session's. D5's criterion at :259 calls its `env.keep` test one `which stays`, but no test holds the rows to `env.keep`; `sandboxhub/judge_test.go` compares another list. D4's and D13's criteria (:253, :270) say `the check start refuses`, while D4 and D13 place the refusal in the start's resolution, which `TestForAgent` drives."
    fix: "In decision-record.md, rewrite the D6 criterion at :260-261: the `PATH` corners are rows of `TestTentAccount` in `internal/shuttleengine/tenter_test.go`, tier 0, beside `ACodeRunStartedWithTheShimDirectoryOnPathGetsAPathWithoutIt`, with one row each for a session and a code run. One row of `TestConfinement_Line` pins only that a literal `PATH` value is written in place of `\"$PATH\"`. Drop `TestCodeRunConfinement` and `TestRunner_StartsSessionsInTenter` from it. Rewrite the D2 criterion at :251: extend `TestAgentPolicy_CodeATaskSessionStartsWritesTheWorktreeAndNotTheAccount` (tier 1) with assertions that the nested code writes beneath tenter's `TMPDIR` and beneath the hub's agent cache, and drop the admission of a new test. At :259, replace `which stays` with `a new tier-0 test, since no test holds the rows to env.keep`, unless R2-F1's fix drops the criterion. At :253 and :270, replace `the check start refuses` with `the start's resolution refuses`. Unverified: that the nested-start test's body can run a Go build in its nested start (its body was not read), and that each moved assertion still fails once the code it covers is broken."
  - id: R2-F6
    severity: LOW
    class: consistency
    origin: lens:bound-breaker
    carries: F14
    location: _lym/discussion/decision-record.md:67
    summary: "D4 refuses a start whose cache value is a link (:67), yet its Bound (:79-80) says a subdirectory replaced with a link that resolves to a directory takes the tool's writes there, bounded by the tent. Neither holds for lym's own creation. `createGoCachesAhead` runs `os.MkdirAll` on the host before Prepare and only logs a failure (`internal/shuttleengine/tenter.go:655-666`, `internal/tenting/grantssections.go:117`). So a session that links `{agent_cache}/nuget` to another host directory has lym create directories at the link's target, outside every tent, before any refusal runs."
    fix: "In D4 (decision-record.md:65-67), state that both creation sites, the start's resolution and `createGoCachesAhead`, check each `{agent_cache}` value component by component without following links, and create nothing beneath a link or outside the cache. `createGoCachesAhead` skips the creation on a failed check and leaves the refusal to the resolution, which refuses before it creates. Replace the Bound at :79-80 with: `A subdirectory a session replaced with a link refuses that hub's later starts until the operator removes it from a host shell.`"
  - id: R2-F7
    severity: LOW
    class: design
    origin: lens:bound-breaker
    carries: F4
    location: _lym/discussion/decision-record.md:163
    summary: "D10 recognises only tenter's `required: true` line, but tenter checks the approval first. A layer enforced at approval and missing now is refused by `approval.Check` with `tenter: <layer> was enforced when config <dir> was approved and is missing now; run tenter approve` (`ErrLayerDropped`, tenter v0.13.0 `internal/approval/check.go:55-63`). `refusedStart` then gives the approval way forward, and D10's message shows only after a re-approval. A layer lost on Neve is that case."
    fix: "In D10 (decision-record.md:163-164), add that `refusedStart` also recognises tenter's line `tenter: <layer> was enforced when config <dir> was approved and is missing now` (tenter v0.13.0 `internal/approval/check.go`, `ErrLayerDropped`), and replaces its way forward with the same one naming the layer and `shuttle.tenting`. Add a second row to the D10 criterion beside the first, for that line."
  - id: R2-F8
    severity: LOW
    class: design
    origin: handler
    carries: F10
    location: _lym/discussion/decision-record.md:244
    summary: "The Rust row of D5 still leaves a tool fact to later: the Open-risks line says rustup's documentation does not settle what its proxies read of `CARGO_HOME`, and no Rust start was tried. The C# facts are now pinned in Constraints."
    fix: "Replace the Open-risks line at decision-record.md:244 with a pinned fact or a stated bound. Either quote the cargo book's Environment variables page on `CARGO_HOME` and rustup's source for what its proxy passes to cargo, recorded in Constraints. Or add to D5's Rust bullet the Bound: `A cargo subcommand installed in ~/.cargo/bin runs in a tent only when ~/.cargo/bin is on the PATH lym resolves (D6).` Then drop the line. Unverified: the cargo book's and rustup's wording, which the writer quotes."
prior:
  - id: F1
    status: resolved
    answer: "D4 at :68-71 has `readyHome` add the per-hub cache that `internal/lymdirs` builds, beside the records and git-dir roots, while tenting is on. The template drops both machine-wide entries. The root no longer passes through `configuredWritableRoots`, and `configengine.Dirs.Board` gives the engine the hub."
  - id: F2
    status: open
  - id: F3
    status: open
  - id: F4
    status: open
  - id: F5
    status: open
  - id: F6
    status: resolved
    answer: "D4 at :66 gives `createGoCachesAhead` the new source; it runs before Prepare on launch, open (`open.go:207`) and relaunch (`relaunch.go:66`). The link gap it opens is carried in R2-F6."
  - id: F7
    status: open
  - id: F8
    status: resolved
    answer: D9 states the lock counts, the 300-byte estimate against session_bytes 16384, and a Bound that the first cold restore is refused until the operator raises the budget.
  - id: F9
    status: open
  - id: F10
    status: open
  - id: F11
    status: resolved
    answer: "Settled by the added entry `One landing change, waiting on the tenter release after v0.13.0 (answers F11, Q13)`. That entry also directs the fixer to drop the Open-risks question line at decision-record.md:246."
  - id: F12
    status: resolved
    answer: "Settled by the added entry `D5 replaces the NuGet cache placement of note trial-step3-rerun-cs-sbone once it lands; the note's trial is unchanged (answers F12, Q12)`. That entry also directs the fixer to drop the Open-risks question line at decision-record.md:243."
  - id: F13
    status: resolved
    answer: D5's C# bullet lists the literal DOTNET and MSBuild settings it takes and says it takes none of the farm's home and temp entries.
  - id: F14
    status: open
  - id: F15
    status: resolved
    answer: D10's Bound names the copy approved without required true and the start nested in a non-tenter sandbox.
  - id: F16
    status: resolved
    answer: D6's probe covers etc/npmrc and lib/node_modules/npm/npmrc.
  - id: F17
    status: resolved
    answer: Scope In takes the policy from tenter's fixture, and Scope Out names tenter's fixture and code changes.
  - id: F18
    status: resolved
    answer: D6 records the readlink result on Neve and the link chain.
  - id: F19
    status: resolved
    answer: The D10 criterion has the Review line that both copies set required true.
  - id: F20
    status: resolved
    answer: D2 is retitled and states that lym's own writes stay under its temp root; the D12 criterion names tenter's TMPDIR for a nested start.
  - id: F21
    status: outdated
    answer: "The added entry `One landing change, waiting on the tenter release after v0.13.0 (answers F11, Q13)` answers Q13, so the question line F21 asked for is now to be dropped, as that entry directs."
---

### [MEDIUM] D5's tent-over-session precedence has no site, and a tented rename check breaks it

**Location:** `_lym/discussion/decision-record.md:89`

**Issue:** `hubgeom.sessionEnv` (`internal/hubgeom/hubgeom.go:178`) merges the row's session settings into `hubgeom.EnvEntries`.
`languageconfig.RenameCheckRunnerWithEnv` passes those entries to `LineWithEnv` (`internal/languageconfig/renamecheck.go:70`), which writes them as `NAME="$NAME"` after the `Confinement.Env` assignments (`internal/tenting/paneline.go:41-66`).
The session value therefore wins inside the tent, against D5's rule, and the rationale's claim that code runs never read the session settings is false.
The record also leaves open whether tent settings travel through `Confinement.Env` or `env.keep`, and D2's way forward and D5's `env.keep` test depend on that answer.
The walkthrough lens's `env.keep` finding and the interactions lens's D2 way-forward finding are folded in here.

### [MEDIUM] D13's and D4's refusals in the resolution carry no operator-approval mark

**Location:** `_lym/discussion/decision-record.md:193`

**Issue:** The only `RefusalOperatorApproval` marks are in `refusedStart` (`internal/shuttleengine/tenter.go:263`) and `tenterreach.go:190`.
An error from `forAgent` comes back through `tentConfinement`'s callers unmarked, and `awaitsApproval` (`internal/sheddriver/driverules.go:357`) does not halt on it.
D13's Bound, that runs halt until the operator acts, does not hold, and at the deploy that misroutes every tented run of every hub.
The interactions lens raised the same finding.

### [MEDIUM] D4's Bound leaves out a planted Go test result that passes another run's gate

**Location:** `_lym/discussion/decision-record.md:74`

**Issue:** The gate's `GOFLAGS` (`_bolt/_lym/config/gate.yaml:9,20,33`) carry no `-count=1`, and D5 points host-started tented code runs at the per-hub `GOCACHE`.
A test-result entry one session plants is served to a later gate run of the same hub.
D4 names build-cache planting but states only what planted config files do, and a forged pass is a break that lands wrong code.

### [MEDIUM] D6's resolved PATH changes what a revival gets, against a pinned rule

**Location:** `_lym/discussion/decision-record.md:113`

**Issue:** `reviveLine` takes its `PATH` from `sessionPath` (`internal/shuttleengine/tenter.go:567`), so D6's change hands a revival the reviving process's `PATH`.
`TestTentAccount`'s row `ARevivalTakesNothingFromTheStartingProcesssPath` pins that a revival reads nothing of that `PATH`.
D6 states neither which `PATH` a revival takes nor that the rule changes.

### [MEDIUM] The criteria still ask for redundant tests and name the wrong refusal site

**Location:** `_lym/discussion/decision-record.md:260`

**Issue:** D6 spreads one behaviour over three tests, while `TestTentAccount` is the existing table over the `PATH` of each start kind.
D2 admits a new test where `TestAgentPolicy_CodeATaskSessionStartsWritesTheWorktreeAndNotTheAccount` already drives a nested start.
D5 calls a test that does not exist `which stays`.
D4's and D13's criteria call the refusal a check start's while `TestForAgent` drives the resolution; the interactions lens's criterion finding is folded in here.

### [LOW] D4's link rule contradicts its Bound and misses lym's own host-side creation

**Location:** `_lym/discussion/decision-record.md:67`

**Issue:** `createGoCachesAhead` follows a planted link with `os.MkdirAll` on the host before any refusal, and only logs a failure.
D4 refuses a link value in one sentence and lets a linked subdirectory take writes in its Bound.
The bound-breaker, existing-paths and interactions lenses each raised this.
It is carried at F14's LOW, since a carried finding keeps or lowers its severity.

### [LOW] D10 misses tenter's layer-dropped refusal

**Location:** `_lym/discussion/decision-record.md:163`

**Issue:** tenter refuses a layer lost since approval in `approval.Check`, ahead of its `required` check, with a line `refusedStart` does not recognise.
The operator sees the approval way forward first.

### [LOW] The Rust row's CARGO_HOME fact is still left for later

**Location:** `_lym/discussion/decision-record.md:244`

**Issue:** The Open-risks line still defers what rustup's proxy and cargo do with a moved `CARGO_HOME`, which the rubric counts as a deferred research question.
The fixer's narrowing (fixed-differently) pinned the C# facts, but not this one.

## Rejected

- The interactions lens's F-D, the Open-risks question lines at :243 and :246 and the ledger's Q12 and Q13: in an incremental round a new finding must be BLOCKING. Both added entries already direct the fixer to drop those lines, as the answers for F11, F12 and F21 note.
- The bound-breaker lens's D9 note that a C# hub may also be refused: the lens itself judged it held by D9's general Bound, and it raises no finding.
