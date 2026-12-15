---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/orchcli/watch_test.go:143
    summary: "TestWatch_RecordsTheThresholdsOfTheConfigItLoads hand-writes orch.yaml, the config of another module (orchengine), which PATTERN-test-stand-ins forbids."
    fix: "In TestWatch_RecordsTheThresholdsOfTheConfigItLoads, replace the os.WriteFile of orch.yaml with configengine.Set(fabricengine.ConfigDirs(c.location), orchengine.ConfigSpec(), configengine.LayerWorktree, []yamlengine.KV{{Key: \"threshold_tokens\", Value: \"160000\"}}), and fail the test on its error. Import internal/fabricengine and internal/yamlengine in the test file. Keep the os.MkdirAll of the config directory before the call, since Set refuses an anchor without its _lym directory. The fixture hub has no Bolt directory, so the worktree layer is the base layer and Set scaffolds the file from the template. Keep the assertion on 160000, which differs from the 1234 the receiver is built with. Unverified: that the test still fails once the WatchConfig call in internal/orchcli/watch.go is removed; check it while editing."
  - id: F2
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/orchengine/watcher.go:617
    summary: "A defer reply to a hard cycle request is still dropped with only a log line, so the orch still believes the cycle is deferred; the board entry's Related section raises this and no ruling accepts leaving it out."
    fix: "Leave the code in place and defer the choice to the run's parent. Choice one: accept the gap, with a ruling on this run or a board note for a task of its own. Choice two: build it here, by having readReplies in internal/orchengine/watcher.go post a short refusal to the orch strand through w.creel.Post in the branch where st.CycleTrigger is not TriggerSoft, saying that the defer was refused and the note is still due, and then remove the Not addressed entry from _lym/landing/summary.md. Unverified for choice two: whether creel delivers that mail while the watcher's own hold stands, and whether a failed mailbox acknowledgement would post it twice."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: _lym/landing/summary.md#What changes
    summary: "The change description leaves out the overview change: the beam window's orch line now draws the thresholds the watcher recorded instead of the configured ones."
    fix: "Under ## What changes in _lym/landing/summary.md, add a bullet saying that the overview's orch line draws the thresholds the running watcher recorded, that it falls back to the configured ones when the watcher has exited or recorded none, and that a watcher killed without an exit record leaves its last thresholds drawn."
---

### [BLOCKING] The watch verb's new test hand-writes another module's config

**Location:** `internal/orchcli/watch_test.go:143`

**Issue:** The test writes `orch.yaml` with `os.WriteFile`.
That file is `orchengine`'s config, and the test sits in `orchcli`.
`pattern/PATTERN-test-stand-ins.md` says a config file of another module is written "by `configengine.Set` over that module's template",
and that "No change adds a stand-in this rule forbids."
No commit in the range carries a `Pattern-Departure:` trailer.
The practical harm is small; the severity follows the rule that every violation of a listed constraint is BLOCKING.
`internal/orchengine/watcher_config_test.go` writes the same file from inside its own module and is not affected.

### [MEDIUM] A refused `defer` is still silent to the orch

**Location:** `internal/orchengine/watcher.go:617`

**Issue:** The board entry's Related section describes the orch believing a hard cycle is deferred until it times out,
and says "The answer could say that the defer was refused."
The diff leaves `readReplies` as it was: it logs "defer ignored, only a soft cycle may be declined" and continues.
`_lym/landing/summary.md` lists the gap under `## Not addressed`, since telling the orch "needs a message of its own".
The entry words the request as optional and keeps it outside its suggested fixes, so this is no plain miss.
The record holds no ruling or added entry that settles it, so the choice is the parent's.

### [LOW] The change description omits the overview change

**Location:** `_lym/landing/summary.md`, `## What changes`

**Issue:** `overviewLabeledOrchLine` in `internal/battencli/overvieworch.go` now prefers the watcher's recorded thresholds over the configured ones.
The description names only `lym orch status` as showing them.
A reviewer does not learn from it that the beam window changes too.

## Focus verdicts

- **Reload of the thresholds:** not a defect.
  `refreshConfig` runs on each tick over a live strand, before any trigger is chosen, and loads the config when a layer file's stamp changed.
  Every threshold read in `tickIdle` goes through `w.cfg`, the re-read check before a cycle included.
  A config that does not load keeps the last good one, warns once and is no tick error.
- **Status output:** not a defect.
  The watcher records its thresholds in `State`, and `lym orch status` prints them beside the configured ones.
  Both are null while no watcher holds the lock or the live one has recorded none.
- **The `defer` problem:** left out, and explained in the change description but in no commit message. F2 carries it.
- **Tests:** `TestWatcher_FollowsAConfigChangedWhileItRuns` raises, breaks and lowers the cap under one live watcher.
  Read against the old start-time-only behaviour, its second tick would start a hard cycle and fail `assertNoCalls`.
  The `cmd/lym/filelength_test.go` change lowers the entry from 1221 to 1213, the file's line count, so it tightens the check.

`lym gate test` over `internal/orchengine`, `internal/orchcli` and `internal/battencli` passed at tier0: 1886 passed, 0 failed, 67 skipped.

## Rejected

- A layer file absent for one poll is taken up as the template thresholds (lens code-correctness, LOW): not reproduced, and the window is the instant git takes to replace the file.
  An absent file resolving to the template is also the loader's declared behaviour.
- `**Blast radius:** orch` is too narrow (lens code-affected-set, part of its second finding): the overview code the diff changes draws only the orch's own line, which `orch` covers.
- `**Door:** two-way` is wrong because the orch state file gains two keys (handler): the keys are additive, older readers ignore them, and a revert of the commit undoes the effect.
- The third suggested fix, a restart notice in `lym config orch`, is not built (handler): the entry asks for it only until the watcher reads its config again, which it now does.
- The overview change is unrequested scope (handler): the overview loads its thresholds once, so a watcher that changes its own while running would leave that line wrong.
