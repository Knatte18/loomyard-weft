---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/orchcli/status.go:184
    summary: "The status help says a lasting difference means the watcher's config does not load, a case in which status prints no thresholds at all."
    fix: "In the Long text of statusCmd in internal/orchcli/status.go, replace the two lines \"watcher_soft_threshold_tokens and watcher_threshold_tokens are the live watcher's\" and \"thresholds, null while none is live; a lasting difference means its config does not load.\" with text that names no cause: \"watcher_soft_threshold_tokens and watcher_threshold_tokens are the live watcher's\" and \"thresholds, null while none is live or it has not polled yet.\" The new text is shorter than the old, so Long stays within maxLongBytes of cmd/lym/clitree_test.go."
  - id: F2
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/orchengine/watcher.go:618
    summary: "The entry's Related point, that the orch is never told its defer reply to a hard request was refused, is left unbuilt with no ruling that takes it out of scope."
    fix: "Leave the code in place and defer this finding to the run's parent. The entry says the answer \"could say that the defer was refused\" and puts it outside its Suggested fix list, and _lym/landing/summary.md lists it under Not addressed. The target needs one of two choices from the parent: a ruling that accepts the gap, with the point filed as a task of its own, or a ruling that this run builds a message from the watcher to the orch when readReplies ignores a defer."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/battencli/overvieworch.go:145
    summary: "The beam overview loads the orch thresholds once at its start, so after a config change it draws limits the watcher no longer acts on."
    fix: "In overviewLabeledOrchLine in internal/battencli/overvieworch.go, when orch.State.WatcherExit is empty and orch.State.WatcherThresholdTokens is above 0, draw soft and hard from orch.State.WatcherSoftThresholdTokens and orch.State.WatcherThresholdTokens; otherwise keep the told thresholds as now. Both fields are exported ints of orchengine.State, which the function already receives. State the rule in the function's doc comment. Add one row to TestOverviewLabeledOrchLine in internal/battencli/overview_test.go whose state records 120000 and 160000 beside orchThresholds and whose line reads soft 120k / hard 160k; the existing rows record zero and keep their lines. A watcher that was killed leaves WatcherExit empty, so its last recorded thresholds stay drawn until a new watcher starts."
  - id: F4
    severity: LOW
    class: scope
    origin: handler
    location: internal/orchcli/watch_test.go:63
    summary: "No test fails when the watch verb stops calling WatchConfig, which would bring back the reported bug with every test green."
    fix: "Add a case to TestWatch in internal/orchcli/watch_test.go that runs the verb through one live tick. Write an orch.yaml with threshold_tokens 160000 at configengine.ConfigFile(c.location.AnchorPath(), \"orch\"), save a state with Strand g1, give fakeStrands a live g1 in strands and an empty non-nil list in after, and assert that the final state's WatcherThresholdTokens is 160000 and not the 1234 newTestCLI configures. In internal/orchcli/watch.go pass c.sleep to watcher.Run in place of time.Sleep, so the case sets a sleep that returns at once; cli.go:354 sets c.sleep to time.Sleep, and whether every path to the watch verb runs that line is unverified. Also unverified: that the first tick, after it has recorded the thresholds, ends in an error and not a panic, since newTestCLI sets no runner; if it panics, give the case a shuttleengine.Runner over a temporary directory. Confirm that the case fails with the WatchConfig call removed."
---

The diff does what the entry's first two suggested fixes ask.
The watcher stats its config layer files on each tick and loads the config again when one changed, and `lym orch status` prints the thresholds it acts on.
The third suggestion, a restart notice in `lym config orch`, was a stopgap "Until then", so it lapses with this change.

`lym gate test ./internal/orchengine ./internal/orchcli` ran tier0 on this tree: 787 passed, 21 skipped, none failed.
No higher tier was run.

Verdicts on the focus entries:

- **Reload after start:** it works.
  `refreshConfig` runs before the pause handling and the trigger choice, and every use of a threshold reads `w.cfg` at that moment.
  A config that does not load leaves the held one in force, warns once and is no tick error.
- **Status output:** the running watcher's values come from its state file.
  They are null with no live watcher, and a new watcher clears what an earlier one recorded.
  F1 is the one fault.
- **The `defer` reply:** it is left out, which the change description says and the commit messages do not. See F2.
- **Tests:** `TestWatcher_FollowsAConfigChangedWhileItRuns` raises, breaks and lowers the cap under one watcher, and it would fail on the old behaviour.
  The wiring in the watch verb is untested. See F4.
  The `filelength_test.go` entry drops from 1221 to 1213, the file's line count, so that check is tighter than before.

### [MEDIUM] The status help names a cause that status can never show

**Location:** internal/orchcli/status.go:184
**Issue:** The help says "a lasting difference means its config does not load".
`lym orch status` loads the same config in `wireCLI` (`internal/orchcli/cli.go:271`) before it runs, and a load error ends it with an error envelope that holds no thresholds.
A lasting difference that does print therefore has another cause, such as a value taken from `.env`, which the watcher does not follow.
The help sends the operator to the wrong place.
Two lenses found this line.

### [MEDIUM] The refused defer reply is left unbuilt without a ruling

**Location:** internal/orchengine/watcher.go:618
**Issue:** The entry's Related section reports that the orch believes a hard cycle is deferred, because its `defer` reply is answered `ok: true` and then ignored.
The diff leaves that as it was.
The wording is weak, "could say", and the point stands outside the suggested fixes, so the omission may well be right.
The record holds no added entry or ruling that says so, and that call is the parent's.

### [LOW] The beam overview keeps drawing the old thresholds

**Location:** internal/battencli/overvieworch.go:145
**Issue:** `internal/battencli/overview.go:875` loads the thresholds once, when the overview starts, and every orch line is drawn against that copy.
Until this diff a running watcher kept its start-time values too.
Now the watcher moves and the overview does not, so the overview shows a limit that is no longer in force.
The state file it already polls now holds the right values.

### [LOW] The watch verb's config wiring has no test

**Location:** internal/orchcli/watch_test.go:63
**Issue:** The reported bug sat in the watch verb, which loaded the config once.
The new engine test calls `WatchConfig` itself, and both cases of `TestWatch` end before the first tick.
With the `WatchConfig` call in `internal/orchcli/watch.go` removed, every test would still pass and the bug would be back.
I read this from the tests and did not try the removal.

## Rejected

- A layer file that is missing for an instant, as during a git checkout, loads as the template's thresholds (lens code-correctness, LOW): lym writes config atomically, the lens did not reproduce it, and the window has to meet a poll over an idle orch whose context lies between the two caps.
- A threshold taken from `.env` is not followed (lens code-correctness, LOW): the entry asks for a reload "when the file changes", which the diff does, no key of the orch template takes a value from the environment, and the change description states the limit.
- A poll interval below the floor is warned twice at a watcher's start (lens code-correctness, NIT): the warning belongs to each load, and the watcher start makes two.
- The `two-way` door call in the change description, since the state file gains two keys (handler): the keys are additive, and `PATTERN-tolerant-records` has an older binary ignore and keep them.
