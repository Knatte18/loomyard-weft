```yaml
lens: bound-breaker
outcome: reported
```

Task: bound-breaker lens. I attacked every bound, guarantee and claim about existing code that the record states.

**Claims attacked**

1. D1 Bound ("a row adds refusals to the first two and never removes one a site holds fixed"): **broken** at the edges of D5's list of language-neutral entries. See F-c.
2. D1 refusal of an extension that is not lowercase letters and digits, before it joins the guard's `grep -E` pattern: **held**. The only regex-shaped part, `ya?ml`, stays fixed in the site.
3. D2 and D5: the narrowing source is set only on the go row, so `NarrowingTrusted` stays false for none, dotnet and python: **held**. The field is one extension per row and is never derived from a union (`internal/gateslot/scoper.go:158-172`, `internal/landingshed/finalize.go:1306-1328`).
4. D2: `.fsproj` and `.vbproj` join neither list, so both sites keep today's sets: **held** (`internal/shellguard/rows.go:311`, `internal/landingshed/fixcap.go:23-26`).
5. D3: the farm server and the shell guard read the embedded table through `internal/langtable`'s one load of it: **broken** against PATTERN-leaf-packages. See F-a.
6. D3: the toolchain kind's server registry entry names its cache directories by `lymdirs` constants, keeping `internal/langtable`'s imports to the standard library and YAML: **held**. The registry lives in `farmserve`, not in `langtable`.
7. D5: a `none` plan and a plan that does not parse read every path as a test file: **held** (`internal/planparser/reviewclass.go:103-109`, `internal/loomcli/landingdeps.go:788-798`).
8. D5: `computeOverlap` keyed on the `go-packages` rows counts Go package directories in every hub as today: **held** (`internal/landingshed/mergerecord.go:115-140`).
9. D5: the citation check accepts units of any row with a glyph alphabet, and its Go package walk sits behind the go row's extension and fixture directory: **held** (`internal/loomshed/citations.go:182-198`, `:241-260`).
10. D5: every landing and shell guard result for go, none, dotnet and python stays as today: **broken** for `.yml`, `Directory.Build.*` and `.github`. See F-c.
11. D6: "the scan passes on the tree this task leaves": **broken**. See F-b.
12. D6 Bound: whole literals only, so `"doc.go"`, `"_test.go"`, `"conftest.py"` and `"__init__.py"` pass: **held** (`internal/loomshed/docgo.go:58`, `internal/pythonimpact/narrow.go:24,49`).
13. D7: a held farm takes no run until it runs the hub's own `lymfarm` build: **held** (`internal/farmlisten/update.go:20-47`).
14. D7: an older `lymfarm` refuses with today's provisioning error naming the language: **held**. That error's own way forward says "run the gate with a lym of the farm's build" (`internal/farmserve/runner.go:219`), not D7's "deploying both together". The wording differs, and I raise no finding on it.

**Findings**

- **F-a — BLOCKING, design, `_lym/discussion/decision-record.md#D3`**
  - Summary: D3 has the shell guard read the embedded table through `internal/langtable`. PATTERN-leaf-packages closes `internal/shellguard`'s imports to the standard library, `internal/agentname` and `internal/gateslot`, and the record declares no PATTERN-leaf-packages change.
  - Counterexample: the shell guard's language part reads `langtable` directly, so the closed import set is broken. The other route is through `gateslot`, which the record never names.
  - Evidence:
    - `pattern/PATTERN-leaf-packages.md:70-76`
    - `go list` imports of `internal/shellguard`: fmt, agentname, gateslot, maps, slices, strings
    - decision-record.md D3, the paragraph on the farm server and the shell guard
- **F-b — BLOCKING, design, `_lym/discussion/decision-record.md#D6`**
  - Summary: the claim that the scan passes on the tree this task leaves rests on an exempt rule, "implements a kind", that several Go-only files fit under no D3 kind. Those files hold whole literals that D6 scans for.
  - Counterexamples:
    - `internal/gatecli/budget.go:448,464` (`".go"`, the package time budget), outside the gate extras kind's listed members
    - `internal/gatecli/gomodule.go:58,80` (`".go"`)
    - `internal/gatecli/tierrun.go:994` (`"go.mod"`, `modulePathOf`)
    - `internal/planparser/nestedmodules.go:16` (`"go.mod"`)
    - `internal/planparser/verifypackage.go:162`
    - `internal/planparser/targetdirs.go:147,407`
    - `internal/planparser/exportname.go:31`
    - the `planglyph` files `buildenv.go`, `callercoverage.go`, `deleteorder.go` and `typesload.go`
  - None of these reads a row field D2 defines, and none is a listed exemption. The D6 acceptance criterion therefore fails, unless the implementer widens a kind or the exempt set beyond what D3 states.
- **F-c — MEDIUM, consistency, `_lym/discussion/decision-record.md#D5`**
  - Summary: D5's list of language-neutral entries that "stay fixed in their site" is short of what the sites hold. An implementer who rebuilds a site from the rows plus that list drops refusals, against D1's Bound and D5's no-change claim.
  - Counterexamples:
    - The shell guard refuses `ya?ml`, so `.yml` too, but the list says `yaml` only (`internal/shellguard/rows.go:311`).
    - The fixer cap also refuses the `.github` segment and the `.NET` `Directory.Build.` prefix, for example `Directory.Build.rsp` (`internal/landingshed/fixcap.go:83-95`). Neither the list nor D2's dotnet row names them.
    - `Directory.Build.` is a .NET build-config name compared outside the table, against D5's own rule that no site compares a language fact outside it.
  - This is not BLOCKING, so it may fall outside what this incremental round admits; I leave that to the handler.

Tool calls: one grep of `internal/farmlisten/update.go` and `internal/farmserve/*.go`, to test D7's update and refusal claims, which no file in the manifest covered. No throwaway repository was created.
