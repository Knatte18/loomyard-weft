---
verdict: BLOCKING
findings:
  - id: F8
    severity: BLOCKING
    class: consistency
    location: internal/gatecli/keynames.go:26
    summary: "gatecli declares its own reedModule = \"reed\" and paneMemoryMaxKey = \"pane_memory_max_mib\" to name reed's pane cap key in carriedCapKillLine, a second declaration of a name reedengine owns, against PATTERN-code-conventions (a name that can go stale is one named constant, declared once and referenced everywhere). A rename of the reed key leaves the gatecli copy stale with nothing to catch it."
    fix: "In internal/reedengine/config.go, add an exported constant `PaneMemoryMaxKey = \"pane_memory_max_mib\"` with a doc comment, and use it as the key of the Categories map entry at config.go:74 in place of the literal (the yaml struct tag at config.go:40 must stay a literal). In internal/gatecli/keynames.go, delete the reedModule/paneMemoryMaxKey const block. In internal/gatecli/tierrun.go carriedCapKillLine, replace configengine.KeyName(reedModule, paneMemoryMaxKey) with configengine.KeyName(reedengine.ConfigSpec().Name, reedengine.PaneMemoryMaxKey), the form internal/reedcli/placewindowchild.go:182 uses for dobbyengine's key, and add the reedengine import to tierrun.go. gatecli already imports internal/reedengine (internal/gatecli/cardfixer.go:23), and reedengine does not depend on gatecli, so no import cycle arises."
prior:
  - id: F1
    status: resolved
    answer: internal/gatecli/doc.go now writes `gate.tiers.<tier>.memory_mb` in full on both lines.
  - id: F2
    status: resolved
    answer: runTiedChild returns carriedCapKilled; runInvocations sets stops.memoryCap from carriedCapKillLine, which forces a failing exit and memoryStopped; runBuild logs at Warn and writes the line to its log and stderr; TestAKillAtTheCarriedSessionCapFailsTheShellAndIsReported pins both routes.
  - id: F3
    status: resolved
    answer: TestAShellWhoseScopeCannotStartIsRefusedOnlyUnderACarriedCap reaches scopeStartRefusal on the tier and build routes and asserts its text and way forward.
  - id: F4
    status: resolved
    answer: runScopedPlatform runs scopeStarts ahead of a command with no cap to keep and starts it in place when no scope starts; the refusal stays only under a carried cap. The rebuttal of the proposed retry holds, since an exec.Cmd cannot be started twice.
  - id: F5
    status: resolved
    answer: ownMemoryLimits reads memory.swap.max beside memory.max and scopeArgs sets MemorySwapMax to it; a swap.max of max is left unset, which a new scope also holds as max.
  - id: F6
    status: resolved
    answer: Only runScopedPlatform (and its scopeStarts check) sets lowCPUWeight; runMemoryCappedPlatform, the probe and the export_linux_test helpers set none.
  - id: F7
    status: resolved
    answer: The MemoryMB field doc, MemoryLimit's doc and the refusal now say a tier with no cap of its own.
---

### [BLOCKING] gatecli redeclares reed's pane cap key name

**Location:** internal/gatecli/keynames.go:26

**Issue:** The new const block declares `reedModule = "reed"` and `paneMemoryMaxKey = "pane_memory_max_mib"` inside gatecli, so the name of a key that reedengine owns is now declared in two packages.
PATTERN-code-conventions requires a name that can go stale to be one named constant, declared once and referenced everywhere.
The codebase already has the pattern for naming another module's key from outside: `configengine.KeyName(dobbyengine.ConfigSpec().Name, dobbyengine.WindowPlacementKey)` in `internal/reedcli/placewindowchild.go:182`.
The line itself renders correctly today (`reed.pane_memory_max_mib`), so this is a constraint violation, not a wrong message.

## Focus verdicts

- Carried-cap OOM kill: `runScopedPlatform` gives the scope the verb's own cgroup's `memory.max`, and `runMemoryCapped` reads the kill from the scope's own `memory.events`.
  `runTiedChild` returns it as `carriedCapKilled`.
  In `runInvocations` it sets `stops.memoryCap` to `carriedCapKillLine`, which `runTierCommands` prints to stderr, writes to the log, uses to force exit 1 and turns into `memoryStopped`, so the tier is never rerun.
  The tier's Info log carries `session_cap_kill`.
  In `runBuild` it logs a Warn, writes the line to the build log and stderr, and leaves the exit code to decide.
  Reed's OOM watch no longer sees such kills, since the scope is a `run-*.scope`, but the verb now tells the agent directly.
  `TestAKillAtTheCarriedSessionCapFailsTheShellAndIsReported` pins both routes, including the absence of the own-cap line and the `memoryStopped` value.
  Not a defect.
- `scopeStartRefusal`: reached on both routes by `TestAShellWhoseScopeCannotStartIsRefusedOnlyUnderACarriedCap`, asserting its opening text and `way forward:`.
  gatecli is not bound by PATTERN-refusal-way-forward, and the test exists anyway.
  Not a defect.
- Scope-start failure: with a limit of 0 the command runs in place where the probe found no starter, where the environment names no user bus, or where no cap is carried and `scopeStarts` fails; it is refused only under a carried cap (or for a capped tier, through `tierMemoryCapRefusal`).
  `RunScopedVia`'s doc and `internal/gatecli/doc.go` state the same rule.
  Not a defect.
- Limits carried: in a reed pane the scope gets the pane's `memory.max` and its swap limit of 0; in a cgroup allowing swap, `memory.swap.max` of `max` is left unset, and the new scope also holds `max`, while a numeric one is carried.
  Not a defect.
- CPUWeight=1: only `runScopedPlatform` and its `scopeStarts` check set it; `RunMemoryCapped` (testcover's only production caller) and the probe keep the default.
  This matches the board entry and the proc docs.
  Not a defect.
- Config keys and "uncapped" wording in the changed comments, docs and refusals: every key is written in full, or named in full earlier in the same message (the gateslot refusal's trailing `memory_mb`).
  No comment or refusal still calls a tier with no `memory_mb` uncapped; only the test name `TestUncappedTierAndBuildShells…` does, which is no comment, doc or refusal text.
  Not a defect beyond F8.

Run: `lym gate test --tier 1 ./internal/gatecli ./internal/proc` filtered to the new and renamed scope tests discovered 20, passed 20, skipped 0, so the `cpu.weight` assertions ran on this host.

## Rejected

- The carried cap is per scope, not shared: under `--copies N`, every copy's scope gets the pane's full `memory.max`, so the copies together can hold N times the pane cap, where before they shared it in the pane scope.
  The board entry asks for exactly "the same `MemoryMax` as the pane scope", and this incremental round raises new findings only at BLOCKING, so it is not raised.
  The parent may want a board note asking for `doc.go` to state this bound.
