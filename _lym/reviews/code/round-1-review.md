---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/reedengine/doc.go:61
    summary: The reed package doc still says an uncappable pane launches with a Warn naming the cause, and it lists only hosts without a memory controller or Windows; a host with no user bus now logs at Info.
    fix: "In internal/reedengine/doc.go, replace lines 61-62 (\"A pane the cap cannot reach launches uncapped with a Warn naming the cause.\" / \"Such a pane runs on a host whose user manager holds no memory controller, or on Windows.\") with three lines: \"A pane the cap cannot reach launches uncapped, with a Warn naming the cause.\" / \"Such a pane runs on a host whose user manager holds no memory controller, or on Windows.\" / \"On a host whose environment names no user bus the cause is logged at Info instead, since such a host never caps a pane.\""
  - id: F2
    severity: LOW
    class: decision
    origin: lens:code-scope
    location: internal/reedengine/panememory.go:56
    summary: The Goal says reed's no-memory-cap warning never reaches output a caller parses as JSON, but the diff quiets only the no-user-bus case; every other cap failure on a host with a user bus still writes the Warn line to stderr beside a verb's envelope.
    fix: "The parent chooses one: (a) accept the narrowing, since the board entry's Seen section ties the failure to the farm's missing user bus, and a cap that fails on a host that has a bus is a fault worth a warning; or (b) widen the fix so no cap failure's line reaches a verb's JSON output, for example by logging every cap failure at Info and leaving the trace file as its record. The code stays as it is until the parent rules."
  - id: F3
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md#Merge danger
    summary: "The change description's blast radius is farmserve, but the diff also changes proc.CapProcessMemory and reed's pane cap logging, which run on every host that launches a strand pane."
    fix: "In _lym/landing/summary.md, under ## Merge danger, change the line \"**Blast radius:** farmserve\" to \"**Blast radius:** reed\", the module whose pane memory cap and its log line the diff changes on every host."
  - id: F4
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/reedengine/panememory_test.go:1
    summary: The file header still says the test pins that an uncappable pane launches with a warning, while the test now also pins the Info row for a host with no user bus.
    fix: "In internal/reedengine/panememory_test.go line 1, change \"...and that a pane the cap cannot reach still launches with a warning.\" to \"...and that a pane the cap cannot reach still launches, logging the cause at the level its cause takes.\""
---

### [LOW] The reed package doc names Warn for every uncappable pane

**Location:** `internal/reedengine/doc.go:61`

**Issue:** `doc.go:61-62` says a pane the cap cannot reach "launches uncapped with a Warn naming the cause", on a host without a memory controller or on Windows.
`panememory.go:52-54` now logs a host with no user bus at Info, so the package doc no longer matches the code it describes.
The function doc in `panememory.go` was updated; the package doc was left behind.

### [LOW] Only the no-user-bus cap failure stays out of a verb's JSON output

**Location:** `internal/reedengine/panememory.go:56`

**Issue:** The Goal's third point reads "Reed's no-memory-cap warning never reaches output a caller parses as JSON."
The diff routes only `proc.ErrNoUserBus` to Info.
On a host that has a user bus, a missing `busctl`, a refused scope or an absent memory controller still logs the same line at Warn on stderr.
A caller such as `smoke_recordseedresume_test.go` decodes combined output as one envelope, so it would still fail there.
The change description states the narrowing as a deliberate choice ("every other cap failure stays a warning").
It is defensible, because the Seen section ties the failure to the farm's missing bus.
Whether "never" admits it is the parent's call, so this is filed as a `decision`.

### [LOW] Blast radius names less than the diff can break

**Location:** `_lym/landing/summary.md#Merge danger`

**Issue:** The diff changes `capProcessMemoryPlatform`, which `reedengine/lock.go:135` calls for every strand pane on every host, and reed's no-cap log level.
A wrong `namesUserBus` early return would leave panes uncapped and log that only at Info.
That breaks reed's pane cap, which is wider than `farmserve`.
The `two-way` door holds: the diff changes no record format, config meaning or outward push.

### [NIT] The reed pane-memory test's file header still says "with a warning"

**Location:** `internal/reedengine/panememory_test.go:1`

**Issue:** The header says the file pins that an uncappable pane "still launches with a warning".
The test was renamed to drop `WithAWarning`, and its `TheHostHasNoUserBus` row now pins an Info line.

## Rejected

- code-correctness F1 (fixture temp dirs removed before the bootstrap teardown in `TestSmokeDriverStrand_ReentrantAcrossThreeBootstraps`): Go removes every `t.TempDir` of a test in the one cleanup registered at its first `TempDir` call. `writeStubDriverScript` and `hubforge.CopyHub` make that call at lines 181-183, before `registerBootstrapTeardown` at line 199, so the removal runs after the teardown.
- code-affected-set F3 (literals `.claude-account1` and `.credentials.json` in `loggedInAccountEnv`): both constants are unexported in `claudeengine`, so the `loomcli` test cannot reach them, and exporting them for one fixture adds surface for no production caller. A rename makes the two tests fail loudly.

The focus questions were settled as follows:
- `namesUserBus(nil)` reads `os.Environ()`, and `busctl` runs with a nil `Env`, so it inherits the same environment; a host with a user bus takes the unchanged path.
- Every non-`ErrNoUserBus` path in `capPaneMemoryLocked` still logs at Warn.
- Info falls below the default stderr threshold of Warn.
- The fixture HOME and XDG_STATE_HOME reach the launch: through `t.Setenv` in the in-process test, and in the subprocess test through `RunWithEnv`, where the last duplicate key wins.
- The registry seeds from `HOME` through `seedNumbers`.
- `t.Setenv` panics under a parallel test, and Go pauses parallel top-level tests until sequential ones finish, so no other test reads the fixture HOME.
- `/bin/sh` survives in farmserve only in stand-in scripts and test commands, never as the SHELL value; the doc, the constant and the test pin all name `/bin/bash`.
- The scope is the Goal plus the added decision: there is no tier or farm routing change.
- Each fix commit's `Root-Cause:` names the defect its diff removes.
- The proc test keeps the old busctl assertion as a row, so no check is loosened.
- The proc and reed rows pin different contracts, so neither duplicates the other.
