```yaml
lens: walkthrough
outcome: reported
```

Walkthrough lens: I traced each Decision's mechanism end to end, using one concrete case per Decision.

**Decisions walked**
- D1: `language: csharp`, `dotnet`, `python` and absent, run through `checkLanguageRecognized` and join-parts. Purpose met for go, csharp, dotnet and none. A plan naming `python` changes result (F4).
- D2: the dotnet row's Files group (`.cs`) feeding `NarrowingTrusted`. Purpose not met (F1).
- D3: a new row naming only `none`/`whole` kinds walked through gate scope, red-first, farm route and plan checks. Met, apart from narrowing (F1) and the scan (F3). `lym loom fmt x.cs` / `x.md` walked: met by extension, but its input contradicts D5 (F5).
- D4: a tier counter read from tier keys. Met.
- D5: the shell guard's and fixcap's union of build-config facts for the go and dotnet rows. Not met (F2). A dotnet narrowed gate at Finalize: not met (F1).
- D6: the scan over the tree after the Scope sites move. Not met (F3).
- D7: hub `lym` with a python block beside an older `lymfarm`. Old build sent, Provision refused naming the language ("%q is no language the farm runs", `internal/farmserve/dependencies.go:35`). Met.
- D8: dotnet row glyph `csharp` → `glyph.Parse(glyph.Language("csharp"))`. Met (`glyph/parse.go:15`, `glyph/glyph.go:14-17`).
- D9: board mapping. Nothing to execute; met.
- D10: scoper table removed, gate reads the row. Met.

**Findings**

F1. BLOCKING · design · decision-record.md D2/D5
- **Summary:** No Decision says where narrowing source lives.
  Deriving it from D2's Files group makes `.cs`-only and `.py`-only changes "trusted" on dotnet and python hubs, where today they never are.
  That loosens Finalize's narrowed-gate trust.
  The D5 criterion cites a "narrowing source" value that no group defines.
- **Walk:** the dotnet row's Files source extensions are `{.cs}` and its fixture dirs are some set. A `NarrowingTrusted` built from them returns true for `src/A.cs`. Today it returns false, because dotnet's `narrowingSource` is nil (`internal/gateslot/scoper.go:113-116,159-161`). The result feeds `GateNarrowingTrusted` at `internal/landingshed/finalize.go:1319`.
- **Fix:** add an explicit Gate-group field for whether, and over which extension and fixture dir, the gate trusts narrowing. Set it for go only.

F2. MEDIUM · design · decision-record.md D5 (union of every row)
- **Summary:** the shell guard and fixcap disagree today, so no single union of row build-config facts reproduces both.
  The shell guard refuses any `*.mod`/`*.sum` and not `go.work`.
  fixcap lists the names `go.mod`, `go.sum` and `go.work`.
  A dotnet row that holds `.fsproj`/`.vbproj`, which `dotnetscope.go` already treats as project files, would add them to both sites.
- **Evidence:** `internal/shellguard/rows.go:311`, `internal/landingshed/fixcap.go:23,26`, `internal/gatecli/dotnetscope.go:139`.
- **Fix:** D2/D5 state which row field each union site reads, so that each site's results stay what they are today.

F3. MEDIUM · design · decision-record.md D6 exempt set
- **Summary:** the exempt set covers only files that hold a kind's registry entry.
  But the kind implementations live in separate packages that hold extension literals: `internal/dotnetimpact/derive.go`, `internal/pythonimpact/derive.go`, `internal/pythonimpact/narrow.go`, `internal/impactset/derive.go`, `internal/impactset/targets.go` and `internal/loomshed/docgo.go`.
  Neither Scope nor the out-of-scope list names them.
  The scan then fails on the tree this task leaves, contrary to its own criterion, unless the adapter packages are exempt by a stated rule.
- **Evidence:** a grep for `".go"`, `".cs"`, `".py"`, `"go.mod"` and similar outside the Scope sites and the exempt set.
- **Fix:** exempt by rule the packages that implement a kind, not only the registry files, or have those packages read the literals from the row.

F4. LOW · consistency · decision-record.md D1 vs D5
- **Summary:** D5 says every plan result stays the same for `python` and `dotnet`.
  Today `language: python` and `language: dotnet` are refused as `plan-language-unrecognized`.
  Under D1 both resolve to a row and are accepted.
- **Evidence:** `internal/planparser/validate.go:135-143`.
- **Fix:** exempt this intended change from D5's claim, or say so in D1.

F5. LOW · consistency · decision-record.md D3 vs D5
- **Summary:** D5 says the formatter reads "the plan's row, through its front matter".
  But `lym loom fmt` takes file paths and no plan, and D3 picks the row by the file's extension.
  No Decision refuses two rows sharing an extension, which would make that choice ambiguous.
- **Evidence:** `internal/loomcli/fmtverb.go:62,123`.
- **Fix:** D5 lists the formatter under an extension lookup. D1 refuses an extension that two rows share, or names which row wins.

**Tool calls**
1. A grep of shellguard's imports, `checkLanguageRecognized` and `IsTestFile`. The context lacked the plan's language check and shellguard's import set.
2. A grep for language literals outside the Scope and exempt sites, to run D6's scan, which the context had not swept.

I created no throwaway repository.
