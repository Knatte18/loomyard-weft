```yaml
lens: interactions
outcome: reported
```

Lens: interactions. I checked each pair of decisions in `decision-record.md` that acts on the same state, then held each acceptance criterion and constraint against the decisions it touches.

**Pairs checked**
- D2 × D5 (narrowing source): broken. D5's criterion names a field that no D2 group holds, and the obvious derivation from Files changes the result for `dotnet` and `python`.
- D2 × D5 (build-config union): broken. The shell guard's `mod|sum` extensions and fixcap's names `go.mod`/`go.sum`/`go.work` cannot both come out of one row field set unchanged.
- D1 × D5 (plan language `python`): broken. D1 makes `language: python` resolve to a row, while D5 says python's plan result stays as today, and today it is refused.
- D3 × D5 (formatter's reading): broken. D3 has the formatter pick its row by file extension across all rows, while D5 lists it under "plan's row, through its front matter".
- D3 × D5 (union readers get the table as a value): broken, LOW. The shell guard's pattern is a package constant checked at init, and there is no config load to hand the table through.
- D1 × Constraints (lym-files cache dirs) × D2 (farm block cache dir names): broken. `langtable` may import only the standard library and YAML, yet the row must name `lymdirs` constants.
- D5 × Scope × D3 × D6 (`mergerecord.go` `.go` package overlap): broken. No kind or reading covers it, and the hub-row reading changes the result for dotnet.
- D1 bound "widens no guard" × D5 union / narrowing trust: broken, LOW. The bound is stated flat, but row fields feed guards.
- D2 (`none` names go's block) × D1 (farm-ref refusal) × D7 (server runs rows with a block): held.
- D7 × `internal/farmlisten/update.go` (older `lymfarm` outcome): held. The provisioning error arises only when the `lymfarm` installed beside `lym` is itself older.
- D3 (toolchain kind on both farm sides) × D7: held.
- D4 × D1 acceptance (counter key is an unknown key): held.
- D1 (glyph name collision refusal) × D2 Plan group × D8 acceptance: held. quarry's `glyph.Language` values are `go` and `csharp`.
- D1 (csharp/dotnet resolve to one row) × join-parts: held.
- D3 extra-row acceptance × D2 kinds × D6 scan: held.
- D9 × Open risk 2 × acceptance "Review: D9": held. Nothing edits this task's entry or files a task.
- D10 (scoper table removed) × D1 (`gate.scoper` values are row names) × Notes: held.
- D2 (test-file patterns in the Plan group) × fixcap's `IsTestFile`: held.

**Findings**

1. BLOCKING · design · `decision-record.md` D2 Gate group / D5 acceptance bullet
   - The D5 criterion requires each row to yield "narrowing source", but D2 names no such field.
   - Files holds source extensions and fixture dirs for every row. Today only `go` carries `narrowingSource`; `none`, `dotnet` and `python` have nil, so `gateslot.Config.NarrowingTrusted` is always false for them.
   - Deriving trust from the Files group would make `.cs`-only and `.py`-only changes trusted. Finalize's `GateNarrowingTrusted` would then let a narrowed gate judge changes it never judged before.
   - Evidence: `internal/gateslot/scoper.go:92-117,158-171`; `internal/landingshed/finalize.go:1306-1319`.
   - Fix: D2's Gate group names whether the row's narrowed gate is trusted, over which extension and fixture dir. Only `go` sets it.

2. MEDIUM · design · D2 Files group × D5 union reading
   - The shell guard refuses any path ending `.mod` or `.sum`. Fixcap refuses only the exact names `go.mod`, `go.sum`, `go.work`, plus `.csproj`, `.sln`, `.props` and `.targets`.
   - One row field set cannot reproduce both. As names, `foo.sum` stops being refused. As extensions, `.work` becomes newly refused.
   - A dotnet row whose build-config extensions follow `dotnetscope.go`'s `.fsproj`/`.vbproj` would widen both sites.
   - This contradicts D5's "every … landing and shell guard result stays".
   - Evidence: `internal/shellguard/rows.go:311`; `internal/landingshed/fixcap.go:23-26`; `internal/gatecli/dotnetscope.go:139`.
   - Fix: D2 states how the shell guard's extension set and fixcap's names are derived, so both stay exact.

3. MEDIUM · consistency · D1 × D5 (plan language `python`)
   - Today `checkLanguageRecognized` accepts only "", go, csharp and none, so `language: python` is refused.
   - Under D1 it names the python row and passes as a glyph-less plan, which contradicts D5's "for … python, every … plan result stays what it is today".
   - The D1 acceptance test lists only `csharp`, `dotnet`, `go` and absent as accepted.
   - Evidence: `internal/planparser/validate.go:132-146`.
   - Fix: D1 or D5 states that a python plan is accepted from now on and carves it out of D5's no-change claim, or else keeps it refused.

4. MEDIUM · consistency · D3 fmt refusal × D5 reading list
   - D3 has `lym loom fmt` pick a row by the file's extension across all rows: it refuses one no row holds, or one whose formatter kind is `none`.
   - D5 puts the formatter under "the plan's row, through its front matter", but the fmt verb takes files and no plan.
   - Evidence: `internal/loomcli/fmtverb.go:62,96-110`.
   - Fix: D5 lists the formatter under a reading by file extension over every row.

5. MEDIUM · design · D1 import bound × Constraints PATTERN-lym-files × D2 farm block
   - D2 has a farm block hold "its cache directory names", and the Constraint says they "stay named by `lymdirs` constants, the row naming which".
   - D1 lets `internal/langtable` import only the standard library and YAML, so it cannot validate or resolve a `lymdirs` constant. Today the dirs are `lymdirs.FarmGoCacheDirName`, `lymdirs.FarmGoModCacheDirName` and `lymdirs.FarmNuGetPackagesDirName`.
   - The row must therefore carry a symbolic key that some unnamed registry maps to a constant, and no D3 concern declares one.
   - Evidence: `internal/farmserve/golang.go:53-60`; `internal/farmserve/dotnet.go:52-59`.
   - Fix: state where the key-to-`lymdirs` mapping lives, as a D3 concern or in the toolchain kind, or relax D1's import bound.

6. MEDIUM · design · Scope's `internal/landingshed/mergerecord.go` × D5 × D3
   - Scope files `mergerecord.go` under "build-config names", but its literals are `.go` source checks that compute Go package overlap.
   - None of D5's three readings fits it:
     - Reading the hub row's source extension would compute `.cs` directory overlap for a dotnet hub, which changes the result.
     - Keeping `.go` fails D6, since no D3 kind owns it.
   - Evidence: `internal/landingshed/mergerecord.go:115-131`.
   - Fix: D5 names its reading, such as the hub row behind gate extras `go`, or D3 assigns it a kind.

7. LOW · consistency · D3 "receives the table … from the call that loads its config" × D5 union readers
   - The shell guard's language part is a package-level constant that the rows check at init, built for every engine at launch with no config load.
   - D3's handoff rule names no source for a union reader, so either the shell guard reads a package-level table, against D3, or a load path is invented.
   - Evidence: `internal/shellguard/rows.go:92,308-311,371,403`.
   - Fix: D3 states how the union readers (shell guard, fixcap) get the table.

8. LOW · consistency · D1 Bound "widens no guard"
   - Row Files values feed three guards: the shell guard's refusal set, fixcap's build-config refusal and narrowing trust (finding 1).
   - A later row that omits a build-config name lets a fixer touch that file, and a row's narrowing fields let a narrowed gate judge more.
   - The bound holds only because rows ship with lym. D1 should say that rows feed those guards and that only a lym release changes them.

Tool calls (1):
- I ran one grep for three things my context lacked: the accepted values in `checkLanguageRecognized`, where `farmserve` names its cache dirs through `lymdirs`, and which non-test files hold extension literals. The second confirmed finding 5; the third found nothing to report.

No throwaway repositories were created.
