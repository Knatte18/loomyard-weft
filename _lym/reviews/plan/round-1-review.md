---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:affected-set
    location: _lym/plan/16-farm-packages-move.md
    summary: "Card 16's base-package table misses three lym uses in test files that move into the module: gaterun.PrebuiltHoldSuffix (internal/farmserve/trim_test.go:130,133,137), fslink.IsLink (trim_test.go:185) and machinename.Name (internal/farmlisten/update_test.go:146). The moved tests then cannot compile without a lym import, which breaks decouple-in-place-then-move and PATTERN-network-module."
    fix: "Change three cards' Intent text and no targets. (1) Card 12: in the sentence on TestTrimRemovesEveryKindOfItem, say the test names the hold file with the stand-in's `.hold` suffix (card 11 sets it for farmstart.Jobs) in place of gaterun.PrebuiltHoldSuffix, so the file imports no gaterun. (2) Card 16: add a row to the base-package table, `fslink.IsLink` → an os.Lstat check for os.ModeSymlink in the test, since lymnet/internal/links exports only Create and Copy (links.go:16,32). (3) Card 9: in its test bullets, say TestAListenerReportsItsReleaseAndPushesOnlyAVerifiedNewerOne sets Options.Machine to a fixed name and asserts that name, in place of machinename.Name(). Unverified: the value of gaterun.PrebuiltHoldSuffix, and so whether the test still holds what it holds today under the stand-in's suffix."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: lens:guard-reach
    location: _lym/plan/11-farm-starter.md
    summary: "The stand-in refuses \"a job that asks for a guard\", but card 10's Guards also carries the pipe wait and sample period, which the kept tests set (runner_integration_linux_test.go:140, runsession_integration_linux_test.go:76, socket_integration_linux_test.go:74). Refusing on any non-zero Guards breaks card 15's claim that no request asks for a guard, and D3's acceptance that the moved tier1 tests pass unchanged."
    fix: "In card 11's Jobs bullets, define the refusal's trigger as Guards.Watching or Guards.MemoryGuarding set, or a non-nil Prebuild. Say the stand-in applies PipeWaitDelay as the commands' wait delay and ignores SamplePeriod, BusyQuit and MemoryQuit. In card 15, change \"asks for no guard\" to \"turns neither guard on and asks for no prebuild\"."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:guard-reach
    location: _lym/plan/09-link-channels.md
    summary: "The farm's FrameProvisionState answer to a pushed release, which names why the farm is down, reaches the record only through ProvisionChannel's Receive. A listener with no provision channel drops it, so the release-down cause depends on the farm consumer, against the overview's channels-by-name decision that releases stay the listener's own."
    fix: "In card 9's Intent, keep FrameProvisionState in hub.control's own cases: the link half writes the record through the HeldLink's report as today, and ProvisionChannel claims no frame type the listener reads. Drop the sentence that Receive may come before Open for a pushed release. Restate Run's wiring guard so a channel may not claim FrameProvisionState."
  - id: F4
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/plan/18-sshd-container.md
    summary: "Card 18's forced-command script sets RoleEnv to \"the farm role\", but card 11 defines no role of that name: ServeRole selects the farm modes by the command line, knows only the helper roles cards 11 and 18 name (sshd-init, sshd-connect), and exits 2 on an unknown name. The script's binary would exit 2 before it serves `farm entry`."
    fix: "In card 18's /var/lib/lymfarm/lym bullet, have the script execute the copied test binary with today's forced command line (`farm entry <peer>`, peerengine/setup.go:165) and the EntryFlags, setting no role variable, since card 11's ServeRole selects the farm mode by its first word. Alternatively, have card 11 name a farm role that ServeRole knows and card 18 set that name. Make the overview's helper-role-by-command-line decision say which."
  - id: F5
    severity: MEDIUM
    class: scope
    origin: lens:affected-set
    location: _lym/plan/08-farmwire-move.md
    summary: "Card 8 retypes LayoutOf's argument to farmlang.DependencyKind and says the test files change only their import line and layout qualifiers. internal/farmserve/npmlock_integration_test.go:105 (tarballFiles) passes langtable.DependenciesNPMLock to it, so farmserve's tests stop compiling at card 8's gate."
    fix: "In card 8's Intent, after the sentence on farmlang.DependencyKind(kind.String()), add that the farmserve test helper tarballFiles converts its kind the same way, until card 12 keys it by farmlang's constant."
  - id: F6
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/plan/16-farm-packages-move.md
    summary: "Card 16 maps fsx.AtomicWriteBytes to records.WriteFile with mode 0644 for the pid file and the tree list. AtomicWriteBytes writes through os.CreateTemp (internal/fsx/fsx.go:57), so both files are 0600 today. That changes a file mode, against the card's claim that no path on disk changes and against the move-only rule."
    fix: "In card 16's base-package table, write mode 0600 in the fsx.AtomicWriteBytes row, the mode os.CreateTemp gives the files today."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:repo-invariants
    location: _lym/plan/08-farmwire-move.md
    summary: "internal/farmwire/doc.go:69 calls the DependencyLayout of the language's dependency kind the protocol's own, but card 8 moves DependencyLayout to lymnet/farmlang/layout.go. The network layer's package doc would then describe a farm-layer type."
    fix: "In card 8's Intent, add that the renamed lymnet/farmwire/doc.go names the dependency root's layout as the farm layer's (farmlang.DependencyLayout) or drops that sentence, and that lymnet/farmlang's package doc carries it."
---

### [BLOCKING] The base-package swap misses three lym uses in moved tests

**Location:** `_lym/plan/16-farm-packages-move.md`

**Issue:** Card 16 says the move changes only import paths, qualifiers and base packages, and its table lists those packages.
Three lym uses in test files the card moves have no counterpart in the table, and no earlier card removes them:

- `TestTrimRemovesEveryKindOfItem` uses `gaterun.PrebuiltHoldSuffix` (`internal/farmserve/trim_test.go:130,133,137`). Card 12 says only that the test takes `farmstart.Jobs`.
- `TestTrimLeavesTheCachesBehindSharedCacheLinks` uses `fslink.IsLink` (`trim_test.go:185`). The table maps `fslink` to `internal/links.Create`, and `lymnet/internal/links` exports only `Create` and `Copy`.
- `TestAListenerReportsItsReleaseAndPushesOnlyAVerifiedNewerOne` uses `machinename.Name()` (`internal/farmlisten/update_test.go:146`). Card 9 replaces only the production calls with `Options.Machine`.

After card 16 each of these tests would need a lym import, which the module's `go.mod` and `PATTERN-network-module` forbid.

### [MEDIUM] The stand-in's guard refusal has no defined trigger

**Location:** `_lym/plan/11-farm-starter.md`

**Issue:** Card 11 refuses a job that asks for a guard.
Card 10's `Guards` carries the pipe wait, the sample period, the busy window and the memory limit beside the two switches.
`runRequest` copies all of them into `gaterun.Guards` (`internal/farmserve/runner.go:221-228`).
Several requests that the tests kept on the stand-in set `PipeWaitDelay`.
Card 15 claims that no such request asks for a guard, and that claim holds only if the trigger is the two switches.

### [MEDIUM] The release-down answer depends on the farm's channel

**Location:** `_lym/plan/09-link-channels.md`

**Issue:** Card 9 gives `FrameProvisionState` to `ProvisionChannel` and lets its `Receive` run before `Open`, so that it records a farm's answer to a pushed release.
That answer belongs to the release push, which the overview's `channels-by-name` decision keeps as the listener's own.
A listener wired without the farm channel drops the frame, so the network layer's record of a release refusal depends on its first consumer.

### [MEDIUM] The forced-command script sets a role that ServeRole does not know

**Location:** `_lym/plan/18-sshd-container.md`

**Issue:** Card 11's `ServeRole` selects the farm modes by the arguments' first word and selects named helper roles by `RoleEnv`.
It ends with exit 2 on a name it does not know.
Card 18 adds the `sshd-init` and `sshd-connect` roles, yet has the script at `/var/lib/lymfarm/lym` set `RoleEnv` to "the farm role", which neither card defines.
Today's forced command line is `<server path> farm entry <peer>` (`lymnet/peerengine/setup.go:165`), so the command line already selects the mode.

### [MEDIUM] Card 8 misses the test caller of LayoutOf

**Location:** `_lym/plan/08-farmwire-move.md`

**Issue:** `tarballFiles` in `internal/farmserve/npmlock_integration_test.go:105` calls `farmwire.LayoutOf(langtable.DependenciesNPMLock)`.
Once card 8 keys `LayoutOf` by `farmlang.DependencyKind`, that call no longer compiles.
Card 12 edits the helper, but only after card 8's gate has run.

### [LOW] The pid file and tree list change mode on the move

**Location:** `_lym/plan/16-farm-packages-move.md`

**Issue:** `fsx.AtomicWriteBytes` renames a file made by `os.CreateTemp`, so the pid file and the tree list are mode 0600 today (`internal/fsx/fsx.go:50-76`).
Card 16's table writes them at 0644 through `records.WriteFile`.

### [LOW] The protocol's doc keeps the moved layout

**Location:** `_lym/plan/08-farmwire-move.md`

**Issue:** `internal/farmwire/doc.go:69` describes `DependencyLayout` as part of the protocol.
Card 8 moves the type to `lymnet/farmlang` and renames `doc.go` with surgical edits only.

## Rejected

- repo-invariants F1 (no `testOnlyCodeAllowed` entries for the functions cards 2–5 and 7 add): the test-only-code guard is `//lym:only upkeep`, so it runs on the landed tree, not at a card's gate. On that tree card 16 gives every one of those functions its production caller: the farm code's `proc`, `lock`, `gitrepo`, `gitexec.VersionLine` and `logger` sites move onto them, and cards 9 and 13 call `FarmFacts`. Card 16's removal of the `watch` and `gitstore` entries matches that end state.
- affected-set F2, F3 and F4 are kept as one finding, F1, since they are one gap in card 16's table.

## Focus departures

- "Card 18: check each step of the sshd container and SetupSSHD against what peerengine writes (…) Which assertions of the flow test can the container as described actually reach?": I checked the forced command line, the sshd drop-in and the entry mode's flags (`-test-policy` exists, `cmd/lym/farm.go:399`), which led to F4. I did not trace each flow assertion's reach through `forward`, because the review's budget went to the move's compile path.
- "Card 12 and 13: (…) Check card 12's tier0 and contract tests against the narrower setup.": I compared `runRequest` with card 10's `Job` fields (each `gaterun.Attempt` field has a carrier). I did not read card 12's tier0 tests row by row.
- "Cards 6, 8, 16 and 17 with repository-wide claims: run each card's grep": I ran the importer greps for cards 8 and 16 and the lymdirs name comparison for card 6, and found no member outside their targets. I did not run card 17's grep.
