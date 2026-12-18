---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-scope
    location: internal/gatecli/counters.go:102
    summary: missingCapabilitySkip adds only the three reasons seen in one Septim call, so other host-capability skips a farm peer can give still leave their tests unrun before a landing
    fix: "In internal/gatecli/counters.go, add to missingCapabilitySkip the alternatives `\\brefuses an unprivileged (?:network|PID) namespace\\b`, `\\bdoes not hand the cpu controller\\b`, `\\blists no memory\\.events\\b` and `\\blists no cgroup v2 path\\b`, which match the skips at internal/creelengine/peer_netns_linux_test.go:28, lymnet/farmlisten/tentpeer_linux_test.go:102, internal/shuttleengine/claudeengine/resume_linux_test.go:32, internal/proc/memorycap_linux_test.go:178, internal/gatecli/tierrun_memorycap_linux_test.go:98 and internal/proc/processscope_state_linux_test.go:77 and :126. Extend the variable's doc comment and the farmdoc.go package doc to name them, and add one skip row per new phrase to the existing table case in TestCounters (internal/gatecli/counters_test.go), raising discovered, skipped and TestsRun by the rows added and listing each in wantToolSkips. Unverified: whether any farm peer gives these reasons today; each is a property of the host, not of every machine, which is the line the counters.go comment draws."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: docs/gate-farm.md:605
    summary: the farm doc lists by name the skip reasons that send a test to the local rerun and omits the three the diff adds
    fix: "In docs/gate-farm.md, after line 605, add a line in the doc's style: `It counts too when its reason says the host has no systemd user manager to cap a scope's memory, has no uv-managed CPython, or that a host name does not resolve there.` Name any phrase F1 adds the same way."
  - id: F3
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: _lym/landing/summary.md#Cost
    summary: "The Goal's Measure asks for the added cost per landing read from `lym gate report`; the Cost section projects it from a pre-change call's logs and says the report cannot separate the rerun"
    fix: "Parent's choice. Either accept the log-derived figure (19 tests, two more test binaries, each built, vetted and run) as the Measure, with the Cost section stating it as a projection from call 1797452787313008557-815929 rather than a reading, or require a finalize-scope call placed on a farm peer from this branch, whose run record and `lym gate report` row the Cost section then quotes, with the moved-test count the rerun's `running only those tests on this machine` line names and the number of test binaries the rerun started."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/farmpython_integration_linux_test.go:201
    summary: the uv skip puts uv's raw stderr after the reason, and the counter matches only a test's last printed line, so a multi-line uv error would hide the `no uv-managed CPython` phrase
    fix: "In requireManagedPython, print uv's stderr first with `t.Logf(\"uv said: %s\", stderr.String())`, then skip with `t.Skipf(\"this machine has no uv-managed CPython %s; `uv python install` installs one\", farmPythonRequirement)`, so the reason is always the test's last printed line (internal/gatecli/counters.go:492 matches only latestLines). Unverified: whether uv's `No interpreter found` error ever runs past one line."
---

### [MEDIUM] The selection covers only one peer's observed skip reasons

**Location:** `internal/gatecli/counters.go:102`

**Issue:** The Goal asks for a local run of the tests a farm call skipped "for the peer's missing capabilities", chosen by skip reason.
The diff adds the three phrases behind Septim's 19 unrun tests.
Several other skips in the repository also name a property of the host, not one that holds on every machine.
Examples: an unprivileged network or PID namespace the host refuses, a user manager that does not hand over the cpu controller, and a cgroup with no `memory.events` or no v2 path.
On a farm peer that lacks one of these, the tests skip, the farm pass stands, and nothing runs them before the landing.
That is the gap the task set out to close.

### [MEDIUM] `docs/gate-farm.md` names the matched reasons and misses the new ones

**Location:** `docs/gate-farm.md:605`

**Issue:** Lines 605–607 list each reason that counts as a host-capability skip for the local rerun: Landlock, the user bus, tenter's approval store, skipped inside a farm run, and tenter does not enforce.
The diff updates `counters.go` and `farmdoc.go` but not this list, so the user doc now under-describes what moves to the hub's machine.

### [MEDIUM] The Measure is projected, not read from `lym gate report`

**Location:** `_lym/landing/summary.md#Cost`

**Issue:** The Goal says to state the added cost "in processes and tests run, read from `lym gate report`".
The Cost section takes 19 tests and two extra test binaries from one call's logs, made before the change.
It says the report folds the rerun into the farm record.
Its line "a farm call like it moves up to 19 more tests from skipped to passed" is a projection with no after-figure.
Whether that meets the Measure is the parent's call.

### [LOW] The uv skip reason may not be the test's last printed line

**Location:** `internal/gatecli/farmpython_integration_linux_test.go:201`

**Issue:** `goJSONCounter` matches a skip against the test's latest printed line only.
The uv skip message ends with uv's stderr, so any uv error that runs past one line pushes the matched phrase off that line.
The test would then stay a farm skip with nothing to rerun it.

## Rejected

- Code-scope finding 3 says the counter change also takes the green carry away from local passes on hosts that lack these capabilities. Rejected: one counter serves every run, so selecting by skip reason forces this. It matches how Landlock and user-bus skips already behave (`internal/gatecore/green.go:117`), and the change description names it under Design decisions.
