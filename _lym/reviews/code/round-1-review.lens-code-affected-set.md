```yaml
lens: code-affected-set
outcome: reported
```

I reviewed the code-affected-set lens. One finding: `internal/gatecli/farmdoc.go` was not updated and now misdescribes the farm.

**What each change reaches, and whether the diff covers it**
- **`uv-python` and `uv-lock` kinds:** `toolchainKindNames` and `dependencyKindNames` in langtable list them. The registries list them too: `hubToolchains`, `serverToolchains`, `dependencyLayouts`, `hubDependencyKinds` and `serverDependencyKinds`. The `docs/languages.md` kinds table has both lines. Covered.
- **Python row's farm block:** the langtable tests, farmserve `TestRunSettings`, the `TestFindToolchain` and `TestBeginProvisionRefusesWhatItCannotMeet` rows (moved to `cobol`), `docs/languages.md`, `docs/gate-farm.md`, `docs/overview.md` and the `toolchains` comment in `internal/gateslot/template.yaml` are all updated. Covered.
- **Signature changes** (`WorktreeDependencies` gains a toolchain argument; `hubToolchain.callerToolchain` takes the programs list; `hubDependencies` gains a toolchain argument and `localCause`): every caller in gatecli farmchoice.go and farmattempt.go is updated, and so are the farmlisten tests. Covered.
- **`State.Provisioned`, `State.Held`, `ToolchainCause`:** written in run.go and accept.go, read in farmattempt.go `Toolchain` and in the socket.go run-start check. The `farmlisten/doc.go` state-record paragraph and Provision paragraph are updated. Covered.
- **`listenerDrainCause` drains on a changed anchor toolchain:** the `lym gate farm listen` Long text (farm.go:67), `docs/gate-farm.md` and `docs/overview.md` are updated. The `gatecli/farmdoc.go` drain list (lines 92–94) is not.
- **`farmBar` gains the dependency-cause bar; the farm attempt falls back on an unprovisioned toolchain:** `docs/gate-farm.md`, `docs/python-hub.md` and the farmroute.go doc comment are updated. The farmdoc.go paragraphs on placement and dependencies (lines 115–173) are not.
- **Wheel-root layout and held marker:** the `farmwire/doc.go` and `farmserve/doc.go` receive, missing and trim paragraphs are updated, and `pattern/PATTERN-sole-parsers.md` gains its entry. Covered.
- **`lymdirs` constants:** used by farmserve python.go, gatecli `farmWheelDir` and the tests. Covered.
- **Declared PATTERN changes:** the directive declares none, so there is nothing to check.
- **Commit trailers:** the two `Loosened-Check:` trailers name rows or tests this branch added itself (`TestEvalMarker` is new in the range). There are no `Pattern-Departure:` or `Root-Cause:` trailers, so the range has none to check.
- **Stencils and specs:** none in the range, and none carries farm-language wording.

**Findings**

1. **MEDIUM, consistency, `internal/gatecli/farmdoc.go:94` (also lines 120 and 164–171).** The package doc for the farm verbs is stale after this diff, in three places:
   - Line 120 still says `gate.scoper` names the farm language as ".NET under `dotnet` and Go under any other". Python is now a farm language.
   - Lines 92–94 list the drain causes without the new one: the anchor worktree's toolchain resolving to another version.
   - Lines 163–171 name only Go's go.sum and .NET's lock and assets dependencies. They don't mention Python's uv.lock wheels, or the new reasons a run stays here: an unsendable uv.lock, and a worktree toolchain the farm neither holds nor is provisioned with.

   Evidence: farmdoc.go:92–94, 120, 163–173 against farm.go:67 and the `listenerDrainCause` change in farm.go, the `farmBar` dependency-cause case at farmroute.go:194, and the `runFarmAttempt` fallback at farmattempt.go:~496. The diff stat shows farmdoc.go untouched.

   Fix: update those three paragraphs to match.

**Tool calls**
- Bash: searched docs and the gatecli, farmserve, farmlisten and gateslot docs plus the pattern files for stale "Go or .NET" farm wording, which the manifest did not cover.
- Bash: searched for drain wording and toolchain-distribution prose in the docs, to find drain descriptions outside the diff.
- Bash: read the drain and toolchain lines of `gatecli/doc.go`, `farmlisten/doc.go` and `docs/gate-farm.md`, to find doc readers of the changed drain and fallback behaviour.
- Bash: grepped `gatecli/farmdoc.go` and checked its diff stat; that file was outside the manifest.
- Read: `gatecli/farmdoc.go` lines 88–185, to check its drain, placement and dependency paragraphs.
- Bash: searched the stencils and `contracts` for farm-language wording, which the manifest did not cover.

I created no throwaway repositories.
