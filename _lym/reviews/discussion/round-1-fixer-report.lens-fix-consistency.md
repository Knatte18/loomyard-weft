```yaml
lens: fix-consistency
outcome: reported
```

Lens fix-consistency: checking that the changed decision-record text agrees with the sibling decisions, criteria and cross-references it touches.

**Findings**

1. **MEDIUM**: D5's opening sentence now contradicts the new Scope entry and D6.
   - **Changed text:** the Scope line that adds "the kind implementations the scope kinds name, `internal/impactset`, `internal/dotnetimpact` and `internal/pythonimpact`, and the Go plan kind's `internal/loomshed/docgo.go`", and D6's new sentence "A kind implementation keeps its literals and reads none from the row".
   - **Summary:** D5 still opens "Every site named in `## Scope` reads the table, its row or its kind's registry entry, and no site compares a language name or a source extension outside them." The sites Scope now names keep their own extension literals and read no row, so that twin sentence was left unchanged.
   - **Evidence:** `internal/dotnetimpact/derive.go:51` (`".cs"`), `internal/pythonimpact/derive.go:69` (`".py"`), `internal/impactset/derive.go:105` (`".go"`), `internal/loomshed/docgo.go:131` (`".go"`).

2. **MEDIUM**: D6's list of exempt kind implementations is closed, but the tree has more language-literal files outside it.
   - **Changed text:** D6's exempt set, "the packages and files that implement a kind (`internal/dotnetimpact`, `internal/pythonimpact`, `internal/impactset` and `internal/loomshed/docgo.go`)", and the matching Scope list.
   - **Summary:** these non-test files hold extension or build-config literals, and neither list nor the out-of-scope tooling covers them:
     - `internal/planglyph/`: `typesload.go`, `buildenv.go`, `callercoverage.go`, `deleteorder.go`, `languagemismatch.go`
     - `internal/planparser/`: `exportname.go`, `nestedmodules.go`, `verifypackage.go`, `targetdirs.go`, `validate.go`
     - `internal/gatecli/`: `gomodule.go`, `only.go`, `budget.go`, `cardtiers.go`, `tierrun.go`, `redfirst.go`, `redfirstdotnet.go`, `dotnetscope.go`
     - `internal/farmlisten/dependencies.go` and `internal/farmwire/dependency.go`

     No decision says these become registry-entry files or read their literals from the row. So the D6 criterion "passes on the tree this task leaves" stays as unmet as F4 found it. The fix only made the exempt list longer.
   - **Evidence:** a grep of non-test `.go` files under `internal/` and `cmd/` for whole-literal `".go"`, `".cs"`, `".py"`, `".mod"`, `".sum"`, `".csproj"`, `".sln"`, `".props"`, `".targets"`, `"go.mod"`, `"go.sum"` and `"go.work"` lists the files above. D2's own new text admits one of them: ".fsproj and .vbproj stay in the dotnet scope kind's code", and that code is `internal/gatecli/dotnetscope.go:139`, which is in neither list.

3. **LOW**: D1's new Bound names a fact that lives in a different group of D2.
   - **Changed text:** "a row's file facts feed the shell guard's refused extensions, the fixer cap's build-config refusal, the fixer cap's test files and the narrowed-gate trust".
   - **Summary:** the test-file patterns sit in D2's **Plan** group, and the fix's own D2 rationale says so ("The test-file patterns sit in the plan group"). The narrowing source sits in the **Gate** group. Neither is in the Files group, so calling them "file facts" disagrees with D2.

4. **LOW**: The PATTERN-test-only-code constraint line was not narrowed the way D3 now is.
   - **Changed text:** D3's new last paragraph, which limits the value-handoff to consumers that load a hub's config and says the farm server and the shell guard read the embedded table through `internal/langtable`'s one load.
   - **Summary:** the constraint still says, without that limit, "the table reaches consumers as a value (D3)". The farm server and the shell guard now read a package-level load, so the line no longer matches D3.

**Calls made**
- One grep of non-test Go files under `internal/` and `cmd/` for whole-literal source extensions and build-config names, run as `git grep`-style `grep -rlE`. My context held only the review's partial grep, so I needed every file outside D6's exempt set that holds such a literal.

I created no throwaway repositories.
