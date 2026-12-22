---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: decision
    location: internal/shuttleengine/revival.go#Revival
    summary: "A stored line of an older tented Claude session is revived without the wrap but still exports the confined config directory, so the session runs outside tenter on a stand-in login no provider accepts."
    fix: "Choose one. (a) Accept the gap: in _lym/landing/summary.md, under \"State an older build wrote still works\", say that a tented Claude strand revived through `lym reed resume` keeps the older build's `claude-tent` config directory, whose stand-in login the provider refuses, and that such a strand is started anew instead; say the same in one sentence of Revival's doc comment. (b) Build the repair: rewrite, in internal/shuttleengine/claudeengine since the directory layout is Claude's own, a leading CLAUDE_CONFIG_DIR export of `<state>/claude-tent/<account>` to that account's own directory before the line is replayed, and carry the session's transcript there, since the `projects` directory is no shared entry (`sharedAccountEntries` in accountregistry.go). (b) adds a mechanism, which the record's \"build nothing in its place\" speaks against."
    origin: handler
  - id: F2
    severity: MEDIUM
    class: scope
    location: internal/shuttleengine/revival.go#Revival
    summary: "No test covers Revival, whose order (the wrap goes, then the filter runs) was held by a row of the removed TestRevivalLine."
    fix: "Add internal/shuttleengine/revival_test.go in package shuttleengine with one tier 0 table test, TestRevival, that passes Revival a filter removing the literal ` --remote-control 'orch-x'` through strings.Replace. Row one: the line `'/opt/bin/lym' tenter run -- 'sh' -c 'claude --resume '\\''s1'\\'' --remote-control '\\''orch-x'\\'''` gives `claude --resume 's1'`. Row two: the unwrapped line `claude --resume 's1' --remote-control 'orch-x'` gives the same. Row one fails when the filter runs before the unwrap, and when the unwrap is dropped."
    origin: lens:code-affected-set
  - id: F3
    severity: LOW
    class: consistency
    location: _lym/landing/summary.md:55
    summary: "The merge danger calls the door two-way although the change ends what `shuttle.tenting: true` means, and the blast radius `shuttle` leaves out creel, dobby, reed and the hub view."
    fix: "In `## Merge danger` of _lym/landing/summary.md write `**Door:** one-way` and `**Blast radius:** sessions`, each line holding that value alone."
    origin: handler
  - id: F4
    severity: LOW
    class: consistency
    location: _lym/landing/summary.md:46
    summary: "The change description does not name four changed tests that the last verify call did not run."
    fix: "Under `## To check by hand` of _lym/landing/summary.md add that these changed tests were not run, each with its call. First, TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet and TestSpawnObservability_ProductionSpawnsAreLogged in cmd/lym: `lym gate test --tier 0 ./cmd/lym -- -run '^(TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet|TestSpawnObservability_ProductionSpawnsAreLogged)$'`. Second, TestStrandLifecycleSerial_RealTmux and TestStrandLifecycle_RealTmux in internal/reedengine: `lym gate test --tier 2 ./internal/reedengine -- -run '^(TestStrandLifecycleSerial_RealTmux|TestStrandLifecycle_RealTmux)$'`. If you run them first, name them with their result instead."
    origin: handler
  - id: F5
    severity: LOW
    class: consistency
    location: internal/sandboxhub/configrules.go:81
    summary: "The sandbox's confinement rule was written for the removed switch and no write can reach it, yet the help text and package doc still announce it."
    fix: "In internal/sandboxhub/configrules.go delete ruleConfinement, its element in configRules, the `category == configengine.CategoryConfinement` branch of judgeKey and confinesMost with its comment. In internal/sandboxhub/doc.go delete the line opening \"A confinement key is admitted only set to its most confining value\". The branch below then refuses such a key, since its category is not CategoryNone, and the yaml import stays in use by holdsEnvMarker."
    origin: lens:code-affected-set
  - id: F6
    severity: LOW
    class: consistency
    location: internal/creelengine/doc.go:86
    summary: "The orch exception to the tented-mail rule is still justified by the orch running unconfined by design, which now holds for every session."
    fix: "At internal/creelengine/doc.go:86 replace \"since the orch runs unconfined by design\" with \"since a tented run agent asks and answers its orch\". At internal/creelengine/tenting.go:191 cut the comment to \"Such an orch takes a tented sender's mail, since a tented run agent asks and answers it.\" At pattern/PATTERN-agent-addressing.md:41 delete the clause \", which runs unconfined by design\", keeping the rest of the bullet."
    origin: lens:code-affected-set
  - id: F7
    severity: LOW
    class: consistency
    location: internal/tenting/tenting.go#InsideEnv
    summary: "The comments on InsideEnv, Inside and CodeStoreEnv say a process in a tent carries the marks, but no code of lym sets them any more, so a program started by hand with `lym tenter run` reads as outside a tent."
    fix: "In internal/tenting/tenting.go say of InsideEnv that an older build's tented session start set it, that lym sets it no longer, and that a tent started by hand carries it only when its policy sets it; say of Inside that it reports whether this process carries that mark. In internal/tenting/codestore.go say of CodeStoreEnv that an older build's tented session start set it. Change comments only; the checks stay."
    origin: lens:code-affected-set
  - id: F8
    severity: NIT
    class: consistency
    location: internal/shuttleengine/codexengine/codexengine.go:333
    summary: "The Launch literal of Prepare closes on its last field's line."
    fix: "At internal/shuttleengine/codexengine/codexengine.go:333 end the CreelHooks field with a comma and put `}, nil` on a line of its own."
    origin: handler
---

The cut does what the goal asks: no start, resume, restart or operator launch renders a tenter wrap, and the config key is retired as other keys are.
Two gaps concern panes an older build started in a tent.
The rest is wording and the change description.

Checks run on this tree:

- `go build ./cmd/lym` and `go vet` of ten changed packages passed.
- `lym gate test` over ten changed packages passed in tier 0, with no failure.
- The two real-tmux strand tests named in F4 passed in tier 2.
- The two `cmd/lym` scans named in F4 were answered from an earlier pass of the same tree, and were not run again.
- No live Claude or Codex session was started.

### The focus questions

1. **No session starts in a tent.** Settled: the launch paths call `Prepare` or `OpenLaunch` and add the strand with no wrap.
   F1 is the one path that still runs on a login stand-in.
2. **Retired key.** Settled: the default, worktree and local layers load any value.
   Shuttle has no machine-category key, so its machine file is never read.
   A new `--set tenting=…` is refused as an unknown key, as for any other retired key.
3. **Over-deletion.** Settled: nothing the study lists as holding without a tent was removed.
   The dobby's login renewal did nothing with tenting off.
4. **Deletion bound.** Settled, with F5 as the leftover outside `internal/tenting`.
   Each remaining symbol of `internal/tenting` has a caller.
5. **Older lines and transcripts.** Both callers install `Revival`, and transcript lookup reads the old directories.
   F1 and F2 are the gaps.
6. **Leftover descriptions.** F5, F6 and F7.
7. **PATTERN entries.** The named tests exist, and the rules hold but for the clause in F6.
8. **Loosened checks.** Each removed test has a trailer.
   F2 is the one assertion found that covered surviving behaviour.
9. **creel's receivers.** Code, refusal text, docs and PATTERN agree but for the reason in F6.

### [MEDIUM] A revived older tented session cannot log in

**Location:** `internal/shuttleengine/revival.go`, `Revival`
**Issue:** At the review base, a confined launch's two pane lines both export the account's confined directory.
`TestPrepare_AConfinedLaunchRunsOnTheConfinedConfigDirectory` pinned that `Cmd` and `ResumeCmd` lead with the export of `claude-tent/1`.
The export lies inside the wrap, so `Unwrap` returns it as part of the line.
The login in that directory holds the token `stand-in`, "which no provider accepts" by the base's `tentconfig.go`.
Only tenter's proxy put the real login in its place.
`lym reed resume` and batten's `ReviveStrands` replay the stored line without preparing a new launch, so the session starts and its first turn fails on the login.
A resume that prepares a new launch is not affected, since it runs on the account's own directory.
The base with the switch off replayed the same line, so this is no regression against `false`.
It now reaches every hub that upgrades with tented strands, and the change description says such state "still works".

### [MEDIUM] The order of unwrap and filter has no test

**Location:** `internal/shuttleengine/revival.go`, `Revival`
**Issue:** The function's own comment gives the constraint: inside a wrap the line is quoted, and an edit there can break the quoting.
The row `TheFilterReadsTheLineInsideTheStoredWrap` of `TestRevivalLine` held it at the base.
`TestUnwrap` and `TestRevivalFilter` each cover one half, and no test calls `Revival`.
Dropping the unwrap would revive an older strand inside a tent, which is what the goal rules out, with every test passing.
The trailer's cause for `TestRevivalLine`, "no launch is wrapped in tenter", does not cover this row.

### [LOW] The merge danger names less than the change does

**Location:** `_lym/landing/summary.md:55`
**Issue:** A hub whose config holds `shuttle.tenting: true` had confined sessions before this change and has unconfined ones after it.
The setting's meaning changes, which the review rules do not admit under a `two-way` door.
A revert does restore the switch for later starts, so the case is weaker than a changed record format.
The diff also changes who creel delivers to, the dobby's ticks, reed's status bar and the hub view, which `shuttle` does not cover.

### [LOW] Four changed tests are not named as unrun

**Location:** `_lym/landing/summary.md:46`
**Issue:** `## To check by hand` names the live sessions and the status bar alone.
The two scans in `cmd/lym` and the two real-tmux tests in `internal/reedengine` were changed and not run by the last verify call.

### [LOW] The sandbox's confinement rule is dead

**Location:** `internal/sandboxhub/configrules.go:81`
**Issue:** `creel.tented_slack_daily_bytes` is the only key left in the category, and `judgeConfigWrite` refuses the whole `creel` module before `judgeKey` runs.
`confinesMost` admits only the boolean `true`, which fits the removed switch and no byte count.
The diff also removed the `TestJudge` rows that covered the branch.
The scope lens raised the same defect.

### [LOW] The reason for the orch exception is stale

**Location:** `internal/creelengine/doc.go:86`
**Issue:** Every session now runs unconfined, so the stated reason would exempt every strand from the rule.
`internal/creelengine/tenting.go:191` already holds the reason that sets an orch apart.

### [LOW] The tent marks have no setter

**Location:** `internal/tenting/tenting.go`, `InsideEnv`
**Issue:** The removed session start set `LYM_TENTED` and `LYM_CODE_STORE`, and a search finds no production code that sets either now.
The readers are kept on purpose, but their comments promise a mark that only a session of an older build carries.

### [NIT] A literal closes on its last field's line

**Location:** `internal/shuttleengine/codexengine/codexengine.go:333`
**Issue:** The removal of `GuardedPaths` left `CreelHooks: creel.flagDir != ""}, nil` on one line, unlike the literals around it.

## Rejected

- The retired key's test has no machine-layer row though its comment says any layer: shuttle has no machine-category key, so that file is never read.
- `shedengine.RefusalOperatorApproval` has no producer left: the change description declares it, and the record's deletion bound names `internal/tenting` alone.
- `CodeStoreEnv` has no setter, so `InCodeStore` could go: it still has a caller in `internal/fabriccli/tented.go`, and the record leaves such remains for later.
- `Revival` panics on a nil filter: both callers pass one, and a guard for wrong use is not wanted.
- The README heading `### Permissions and confinement` is stale: the section still describes how far Codex's own sandbox bounds writes.
