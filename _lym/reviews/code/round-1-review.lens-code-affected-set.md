```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. I looked for everything the diff's changes force outside the lines it touches.

**List: per change, the set I found**

1. **`scopeInvocations` makes one invocation per word of `all_targets` under `oneTargetPerInvocation`**
   - **Scope kinds:** only `ScopeDotnetProjects` sets the property (`scopekind.go:70`), so the other rows and presets are unchanged. Covered.
   - **Callers:** `planTierRuns` (`tiers.go:211`) derives `buildOnly` and `ignoresTargets`, and neither depends on the count. `unrunNestedLine` (`nestedmodules.go:72`) reads only nested directories and dedupes them. Covered.
   - **Readers of `run.invocations`:**
     - `runInvocations` runs them in order and stops at the first failure.
     - `needsPrebuiltLym` checks whether any invocation matches.
     - `runReachesProject` also checks for any match.
     - `narrowToPackages` dedupes by directory and needs a Go module path.
     - `runModules` and `emptytier` key on the module.
     - `withRerootedTargets` handles explicit targets only.
     - `RunDir` takes `invocations[0].dir`, which every split invocation shares.
     - All covered.
   - **Counters:** vstest counts each invocation apart and gets its own TRX directory per invocation (`invocationresults.go`). `noTestNotice` now names one project. Covered.
   - **Farm:** `RunBar` returns `BarCountedInvocations` for more than one vstest invocation (`lymnet/farmcore/placement.go:121`). `docs/gate-farm.md:1071` already says so, and the new sentence in the .NET guide agrees. Covered.
   - **Tests:** the two `tiers_test.go` rows with a two-word value under dotnet are updated. The other dotnet fixtures name one project or solution, so they are unaffected. Covered.
   - **Docs:** `docs/dotnet-hub.md` and `doc.go` are updated. `doc.go:168` (`--all` sets `{targets}` to `all_targets`), `template.yaml:24` and the `gateslot.Tier.AllTargets` comment say where the value comes from, not how it is split. They stay true. `docs/languages.md` and the C# trial report (which uses `LymCsharp.sln`) are unaffected.

2. **Whole-record rule: `ranAllTargets`, `recordPass`, `subtract`, `carriesOverInert`**
   - **Callers:** `runGreenAware` and `needsPeer` read only `plan.invocations`, `reusedFrom`, `carried` and `inertCarried`. `recordInertCarried` gets one entry per module because of `carriedWhole`. Covered.
   - **Two whole entries in one pass:** `joined` replaces an entry with the same key, so a split pass leaves one entry in each record. Covered.
   - **Readers of whole entries:** `covered`, `wholeBase` and `newestWholeAncestor` read a file shape that has not changed. The tier fingerprint has not changed either.
   - **Docs and tests:** the `gatecore` field and function comments, the green paragraph in `doc.go`, and the record and inert-carry tests are updated. The rows in `gatecore/green_test.go` still say what they check.

3. **Rule documents and stencils**
   - `PATTERN-language-table`: the choice stays behind the scope kind's registry entry. Covered.
   - No `pattern/` file, spec, stencil or plugin text found by the search describes the old rule. The directive declares no PATTERN change, and the diff touches no stencil.

4. **Commit message**
   - `Root-Cause:` names the defect the diff removes. There is no departure trailer, and none is needed.

**Findings**

None. I found no member of the affected set that the diff leaves wrong.

Outside my lens: the option check in `tiers.go` recognises only a leading `-`. Whether MSBuild's `/p:` form matters there belongs to code-correctness.

**Tool calls**
1. Read `template.yaml` lines 24 and 64 and the `gateslot.Tier` fields, and searched docs, contracts, plugins, patterns and code for wording about one project, invocations or whole entries. My context held only truncated matches for these.
2. Read the preset section of `docs/languages.md` and the setup in the C# trial report, searched `reinterpret.go`, `hubreconcile`, contracts and plugins for `all_targets`, and listed the dotnet references in three integration test files. My context held only one-line matches for these.

I created no throwaway repository.
