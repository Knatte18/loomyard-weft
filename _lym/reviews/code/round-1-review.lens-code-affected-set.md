```yaml
lens: code-affected-set
outcome: reported
```

Task: review the code-affected-set lens. For each behaviour the diff changes, I looked for everything that reads or asserts it and checked whether the diff leaves any of it wrong.

**List: per change, the set found, covered or not**

1. **`compile` now passes `-buildvcs=false`, so a compiled lym carries no `vcs.*` build settings.**
   - `internal/buildvcs` readers of a lymbin-built binary:
     - `buildvcs.Running` and `OfFile` return the zero `Identity`, so `Label()` renders `unknown`. An unstamped build was already what a host whose tree is not a git checkout produced, so this is not a new state. Covered.
     - `hubreconcile` `runningStamp` and `BuildKey` (stamp.go:31-40) hash the empty identity. The loomcli smoke and prebootstrap tests and `shedverbs/loop_arming_integration_test.go` check that a stamp exists, not its revision. Covered.
     - `configengine/newerbuild.go:95` gives no refusal when `writer.Revision == ""`. Covered.
   - `lymbin.BuildWithLDFlags` callers. A non-empty ldflags always compiles, so these always reach the changed line:
     - `farmlive/update_integration_linux_test.go:222`: `netkit.ProbedCommit` goes through `lymrelease.RunProbe`, which accepts any string commit, the empty one included (runprobe.go:46-50). `buildIDOf` reads the Go build id, not VCS. Covered.
     - `creelcli/smoke_broker_test.go:144` stamps the approval store through `-X`, and `reedcli/smoke_switchseed_test.go:36` stamps `buildinfo.Channel` through `-X`. Neither reads VCS. Covered.
   - `gatecli/farmrun_integration_linux_test.go` `prebuiltCarriesTheCallersIdentity` (:978-1023) asserts a VCS identity. It reads the gate's prebuilt binary built through `gaterun.PrebuildLym`, not `lymbin.compile`, so the change does not reach it. Covered.
   - Prebuilt paths: `internal/gaterun/prebuild.go:114` and `cmd/testtiming/prebuild.go:41` are separate builds that the diff does not touch. `lymbin.prebuilt` returns their binary as is. Nothing there describes lymbin's flags. Covered.
   - Docs and rules that describe lymbin's build:
     - `pattern/PATTERN-test-speed.md:96-100`, `PATTERN-test-isolation.md:81,205-216` and `PATTERN-network-module.md:59` describe the build only as "builds lym" or "returns the prebuilt". None states a VCS setting, so none goes stale.
     - The VCS-stamping mentions in `PATTERN-test-isolation.md:137` and `testmain/gitentry.go:32` concern stray git entries, not lymbin's build.
     - `lymnet`'s counterpart `farmstart` builds no lym, so `PATTERN-network-module` needs no counterpart change. Covered.
2. **Package doc and `compile` doc comment sentences.** These are lymbin's own docs. No other doc restates them. Covered.
3. **Renamed subtest of `TestBuild_ProducesExecutableBinary`, with a new build-info assertion.** No other file names the subtest. Covered.
4. **Commit message of 6aa572f1.** The `Root-Cause:` trailer names the defect the diff removes: the default `-buildvcs=auto` in `compile`. No `Pattern-Departure:` trailer is needed, because the change departs from no entry. Covered.
5. **Declared PATTERN changes.** The directive declares none. The diff does not edit `PATTERN.md` or `pattern/`. Covered.
6. **Stencil wording.** The diff changes no stencil. Not applicable.

**Findings**

None.

**Tool calls**
- Grep of `pattern/`, `PATTERN.md`, `docs/` and `internal/testkit` for `buildvcs`, VCS-stamp mentions and `lymbin`: my context held no rule document or doc text that describes lymbin's build.
- Grep of the `lymbin` lines in the three pattern background files the first search found: to check whether any of them states the build's flags.

I created no throwaway repositories.
