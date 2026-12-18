```yaml
lens: fix-claims
outcome: reported
```

Task: check, through the fix-claims lens, that each claim the fix added or rewrote holds against the code at HEAD.

**Findings**

1. **LOW.** decision-record D5 Rust bullet, new Bound: "A cargo subcommand installed in `~/.cargo/bin` runs in a tent only when `~/.cargo/bin` is on the `PATH` lym resolves (D6)."
   - Summary: this does not hold for a revived session.
   - Evidence: the same fix says a revival's line "keeps the pane shell's `"$PATH"` as today" and that "A revived session gets the pane shell's unresolved `PATH`". So a revived session reaches `~/.cargo/bin` through the pane shell's `PATH`, which lym never resolved. Today `sessionPath` (`internal/shuttleengine/tentaccount.go:193-203`) returns only `ShimDir`, and `LineWithEnv` appends `outerPathTail` `:"$PATH"` (`internal/tenting/paneline.go`). The Bound should say "on the start's `PATH`", or name the revival case.

2. **LOW.** decision-record D4 Bound, new sentence: "a gate's tier run that keeps Go's test result cache (`test_cache: true`) included … a tier without `test_cache` runs with `-count=1`".
   - Summary: a tier with `test_cache: true` and `NoCarry` also runs with `-count=1`, so `test_cache: true` alone does not mean the run reads a planted entry.
   - Evidence: `internal/gateslot/pool.go`, `TierEnv`, has `if !tier.TestCache || tier.NoCarry { return withLeadingGoFlag(env, TestCacheOffFlag) }`. The doc comment says the same: "any other tier gets TestCacheOffFlag, and so does one with NoCarry".

**Checked and holding**
- D5 precedence: `LineWithEnv` writes `NAME="$NAME"` words after the `Confinement.Env` assignments (`paneline.go`). `hubgeom.EnvEntries` loads `sessionEnv`, which merges the row's session settings (`hubgeom.go:151-156`, `:178`). The rename check passes those entries to `LineWithEnv` (`renamecheck.go:70`).
- D13 mark site: `tentConfinement` has exactly three callers, `tenter.go:159`, `:571` and `:762`. These are `codeRunConfinement`, `reviveLine` and `checkTenterStart`, which the fix names.
- D10: tenter v0.13.0 runs `approval.Check` (`cli/command.go:563`) before the `required` check (`:571-573`), so "ahead of the `required` check" holds. The quoted line matches `internal/approval/check.go`.
- D6: `reviveLine` and `checkTenterStart` both call `sessionPath` (`tenter.go:567`, `:758`). A revival's `"$PATH"` today comes from `outerPathTail`.
- D2 criterion: `TestAgentPolicy_CodeATaskSessionStartsWritesTheWorktreeAndNotTheAccount` runs code through `ForAgentUnder` inside a session's start (`agentpolicy_hub_linux_test.go:115-156`).
- D13 criterion: `inGitCheckHub` is staged as a Bolt checkout of its own with its own `grants.yaml` (`tenter_test.go`, around lines 117-133).
- Gate tier runs take their confinement from `codeRunConfinement` (`internal/gatecli/tenting.go:23`, `worktreebuild.go:139`).

**Tool calls**
- One Bash call read `hubgeom.go:146-158` to confirm what `EnvEntries` loads, which my context lacked. The same call grepped every `tentConfinement(` caller under `internal`, because my context had only `tenter.go`'s callers. It also grepped tenter v0.13.0 `cli/command.go` for where `approval.Check` sits against the `required` check, which my context lacked.

I created no throwaway repositories.
