---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: handler
    location: pattern/PATTERN-daemon-wakeups.md:19
    summary: "The list opened by \"These waits alone keep a fixed interval while they spawn, each within the bound given\" is not exhaustive and two of its bounds are too narrow: dobby's loop is missing, shuttle's Wait also captures the pane on every poll in some states, and the discovery loop also spawns ssh."
    fix: "In pattern/PATTERN-daemon-wakeups.md, Backoff bullet: (1) open the list with \"These waits keep a fixed interval while they spawn, each within the bound given:\", without \"alone\", since this review did not check every wait in the tree. (2) End the shuttle Wait item with: \"it also captures the pane at every poll while a dialog stands on it, or while a turn start holds a gate send\". (3) Add an item: \"dobby's loop (internal/dobbyengine/loop.go) reads its runs, and so reed's status, every notice_probe_s while a run is in flight, and doubles its wait up to a minute while none is\". (4) End the discovery-loop item with: \"each wake also spawns one ssh for each login of a peer that has an SSH destination and no direct link\". Put the code names in backticks. The file is 3,826 bytes, so the 10,240-byte cap leaves room."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-reed-panes.md:157
    summary: "The added sentence \"That list also names every option a Go decision may read.\" is false: Go decisions read at least @lym_bindings_build, @lym_test_server, @lym_paused, @lym_strands, @lym_hidden and @lym_own, which the list in internal/reedengine/doc.go lacks, so existing code breaks the rule as reworded."
    fix: "Delete the sentence \"That list also names every option a Go decision may read.\" and the blank line after it from pattern/PATTERN-reed-panes.md; the rule above it stays as it is. In internal/reedengine/doc.go, section \"Display-only options\", replace \"A Go decision reads only these options:\" with \"A Go decision may read any other option, among them:\" and leave the two bullets under it."
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: handler
    location: pattern/PATTERN-peer-join.md:34
    summary: "The WSL bound lost where the service listens: the section's rule says discovery runs only on this machine's tailnet addresses, while in a WSL distribution it listens on the distribution's own address, an exception the text before e779db993 stated and the restored bullets leave out."
    fix: "In pattern/PATTERN-peer-join.md, under \"### The WSL bound\", add as the first bullet of the list opened by \"These rules hold there instead\": \"- Discovery listens on the distribution's own address, which the port proxy reaches, and on no other.\" The code is bindBehindProxy in lymnet/peerservice/discovery.go, which binds that one address. The file is 8,435 bytes, so the cap leaves room."
  - id: F4
    severity: MEDIUM
    class: consistency
    origin: handler
    location: pattern/PATTERN-peer-join.md:39
    summary: "The restored line \"With a host status older than three minutes the machine dials no one\" does not hold: discovery still dials every peer with an SSH destination and no direct link at each refresh, before it reads the status, and at each kick."
    fix: "In pattern/PATTERN-peer-join.md replace the bullet with: \"- With a host status older than three minutes the machine dials no peer over the tailnet, ends no link and keeps every entry; a peer admitted over SSH is still dialled.\" Correct the same claim in two comments: in lymnet/peerservice/doc.go \"While the feed of the status is stale it dials no one, ends no link and keeps every entry.\" and in the comment of Discovery.Run in lymnet/peerservice/discovery.go \"While the status feed is stale it dials no one and ends no link.\", writing \"dials no peer over the tailnet\" for \"dials no one\" in both."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-config-layers.md:11
    summary: "The \"two cases only\" of direct layer-file reads leave out lym config, which prints a layer file's bytes, and \"no such read gives a value lym runs with\" is false for the retired gate.farm.slots, whose count lym peer join takes."
    fix: "In pattern/PATTERN-config-layers.md replace the first case with: \"- to print, rewrite, compare or check that one file, as `lym config`, a reconcile, a reinterpretation, Seed-Child's run settings and a search for a retired key do; the only value lym takes from such a read is the retired `gate.farm.slots`, for `lym peer join`;\" The file is 9,890 bytes, so keep the addition under 350 bytes. That no other such read hands on a value is unverified: internal/dobbyengine/reinterpret.go and internal/driftengine/askparentcarry.go were read in part only."
  - id: F6
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-child-processes.md:21
    summary: "The list of direct os.Executable callers omits cmd/testtiming/redundancy.go, which starts its own program again under a memory cap."
    fix: "In pattern/PATTERN-child-processes.md, after the sentence that ends \"only in a test binary that serves the farm modes itself.\", add: \"`cmd/testtiming`, which is no `lym` command, also calls it, to run itself again under a memory cap.\""
  - id: F7
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-leaf-packages.md:7
    summary: "The section intro says of every listed package that \"the test's allowlist is the set\", but the new buildinfo test holds no allowlist."
    fix: "In pattern/PATTERN-leaf-packages.md, \"Sets held by a test\", replace \"and the test's allowlist is the set\" with \"and the test holds the set\"."
  - id: F8
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/shuttlecli/modelpin_test.go:18
    summary: "The comment on modelPinConstantName says the constant is declared in a `//go:build llm` file, but smoke_run_test.go declares it with no build tag; it is the same outdated tag the diff corrects in llmkit."
    fix: "In internal/shuttlecli/modelpin_test.go replace the second comment line of modelPinConstantName with \"Named as a string, not an identifier, because the scan looks for the name in source text.\" In the file header replace the last sentence with \"It is a source scan at tier0, so it runs without spending money.\" Both of the file's tiergate.Require calls name tier 0."
---

The one commit settles every mismatch in both lists of `e779db993`, and nothing in the diff is out of scope.
The remaining defects are sentences the code does not bear out, mostly where a text claims to be exhaustive.
I ran no test; `go vet` on `internal/buildinfo`, `internal/gatecli`, `internal/lymcwd`, `internal/testkit/llmkit`, `internal/loomcli` and `cmd/lym` reported nothing.

### [MEDIUM] The list of fixed-interval waits is not exhaustive

**Location:** `pattern/PATTERN-daemon-wakeups.md:19`

**Issue:** The list says these waits alone keep a fixed interval while they spawn, each within the bound given.
Three things break that:

- **Dobby's loop is missing.**
  `nextWait` (`internal/dobbyengine/wake.go`) returns the probe interval for as long as a run is in flight, so the wait never doubles then.
  A probe tick asks `RunNotices.DriverAlive`, which reaches `childDriverAlive` in `internal/battencli/wire.go` and there `reed.Status()`.
  The interval is `notice_probe_s`, 30 seconds by default.
  The text before `e779db993` stated that the timer doubles only while no run is in flight.
- **Shuttle's `Wait` captures the pane between liveness polls.**
  `watchDialog` (`internal/shuttleengine/dialog.go`) runs at every poll and captures the pane while its latch is set.
  `startHoldReleased` (`internal/shuttleengine/send.go`) captures it at every poll while a turn start holds a gated send.
  The backoff rule covers a wake that captures a pane, so the bound that only reed's status spawns, every `shuttle.liveness_every_n_polls` polls, is too narrow.
- **The discovery loop also spawns `ssh`.**
  `refresh` calls `dialSSHPeers(false)` at each wake, and that dials each peer with an SSH destination and no direct link, with no backoff.
  The code-affected-set lens found this part.

All three are deliberate in the code, so the text is what changes.

### [MEDIUM] The display-only rule names a list that is not complete

**Location:** `pattern/PATTERN-reed-panes.md:157`

**Issue:** The new sentence makes the short list in `internal/reedengine/doc.go` the full set of options a Go decision may read.
Go code decides on others:

- `bindingsStale` decides from `@lym_bindings_build` whether to pin the bindings again (`bindings.go`).
- `sessionlessSocketHolderPersists` decides on `@lym_test_server` (`lifecycle.go`).
- Listings that Go parses read `@lym_paused`, `@lym_strands`, `@lym_hidden`, `@lym_own`, `@lym_group`, `@lym_overview` and `@lym_shell_check_failed`.

The sentence in `doc.go` was already wrong; the diff turns it into a rule.
The rule itself, that no Go decision reads a display-only option, is sound.

### [MEDIUM] The WSL bound no longer says where the service listens

**Location:** `pattern/PATTERN-peer-join.md:34`

**Issue:** The rule at the top of the section says a machine finds peers only on its tailnet addresses.
A WSL distribution with no `tailscale` of its own holds no such address, and `bindBehindProxy` listens on the distribution's own address instead.
The text before `e779db993` said "The service listens on the distribution's address".
The diff restores the other WSL rules and not this one, so the rule now reads as broken by the code with no exception stated.
The code-scope lens judged that the sentence does not decide whom a machine admits.
I keep the finding because the listening address is what lets any process that reaches the port connect, which the same section relies on.

### [MEDIUM] A stale host status does not stop every dial

**Location:** `pattern/PATTERN-peer-join.md:39`

**Issue:** `refresh` in `lymnet/peerservice/discovery.go` calls `dialSSHPeers(false)` before it reads the status, so the return on `ErrStaleFeed` comes after the SSH dials.
`kicked` dials the SSH peers too.
Only the tailnet dials stop.
The old text and two code comments make the same claim, so the line was restored without a check against the code.

### [LOW] Two direct readers of layer files fit neither stated case

**Location:** `pattern/PATTERN-config-layers.md:11`

**Issue:** `internal/configcli/configcli.go` reads a layer file to print its bytes, for one module and in `printAll`, which is neither a rewrite, a comparison nor a check.
`retiredFarmSlots` in `internal/gateslot/config.go` is a search for a retired key, but its count goes into `Config.RetiredFarmSlots`, and `internal/peercli/join.go` uses it.
That contradicts "no such read gives a value lym runs with".

### [NIT] `cmd/testtiming` calls `os.Executable` directly

**Location:** `pattern/PATTERN-child-processes.md:21`

**Issue:** `runRedundancyCapped` in `cmd/testtiming/redundancy.go` runs its own program again under a memory cap.
It is neither a read of the binary nor one of the three kinds of site the text allows.

### [NIT] The leaf-package intro still speaks of an allowlist for `buildinfo`

**Location:** `pattern/PATTERN-leaf-packages.md:7`

**Issue:** `TestLeafInvariant_ImportsNothing` refuses every import and has no allowlist, while the intro says that each listed package's test has one.

### [NIT] One more comment names the retired `llm` build tag

**Location:** `internal/shuttlecli/modelpin_test.go:18`

**Issue:** `smokeClaudeModel` is declared in `internal/shuttlecli/smoke_run_test.go`, which has no build tag, and no Go file in the repository carries `//go:build llm`.

## Focus answers

1. Peer-join: the relay and SSH sections hold against the old text and the code. F3 and F4 are what is left, both in the WSL bound.
2. Coverage: every mismatch in both lists is decided. The one accidental break left standing, the fake seat engine, is on the board as `bisect-test-fixer-fake` with the label `bug`.
3. Exceptions: each has a deliberate reason in the code or its history. No allowlist in code was widened; F1 and F5 are bounds stated wrongly.
4. Backoff: each listed wait is an exception, and its interval matches the code. F1 holds what is missing.
5. Exhaustive statements: the no-engine packages and the import sets match the tree. F5 and F6 are the gaps in the other two.
6. The `buildinfo` scan covers every production file under any build tag, subdirectories included, and refuses all that the old check refused.
7. Comments and docs agree with the code, apart from F2, F7 and F8.

## Rejected

- `PATTERN-lym-files.md` should name the records lock directory that `seedWeftArtifactExcludes` ignores (code-affected-set): the sentence is about a lock file's name, and the ignored entry is a directory, so it holds as written.
- The old line on gate runs going either way between two machines linked over SSH alone is not restored (handler): it says which side opens the sessions, not whom a machine admits, and `TestFarmConnectionsCrossBothWaysOverOneLogin` still holds it.
- The old condition on when a Windows host sends its announcement is not restored (handler): it bounds what is sent, not who is admitted.
- `docs/benchmarks/test-suite-timing.md` still describes a failing `git rev-parse` as permitted (handler): it records past measurements.
- `bisect-test-fixer-fake` stands on the board as a task while the change description calls it a note (handler): the description's text is out of scope, and the entry has the content and the label the answer key asks for.
