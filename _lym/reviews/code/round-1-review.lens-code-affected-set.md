```yaml
lens: code-affected-set
outcome: reported
```

Task: review of what the diff's changes force outside the lines it touches (lens code-affected-set).

**Affected set, per change**

1. Behaviour: a tier whose command takes targets runs nothing in a repository with no code.
   - `runTest`, `planTierRuns` and `scopeInvocations`, with their doc comments: covered.
   - `RunGate`, and through it adopt's check: covered, since it goes through `runTest`.
   - Red-first callers: covered, since they pass explicit targets.
   - `unrunNestedLine`: covered. It goes through `scopeInvocations` and names nothing under `noCode`.
   - The line `runListed` prints for a run with no invocation (`run.go:643`): **not covered** (A1).
   - The "`carry: false` runs whole" statements:
     - `tiers.go:367`: covered by the added sentence at `tiers.go:371`.
     - `docs/overview.md:1410`: covered by the bullet the diff adds above it.
     - `internal/gatecli/doc.go:265-267`: **not covered** (A2).
     - `docs/dotnet-hub.md:202`, `:227` and `:234`: **not covered** (A2).
   - The build statements at `internal/gatecli/doc.go:385-386`: **not covered** (A2). `docs/dotnet-hub.md:111` still holds in substance.
   - `gate test` help, `template.yaml` and `internal/gateslot/doc.go`: none states anything the change makes false.
   - Stencils: none describes the behaviour.
2. New stderr line "the repository holds no … code": asserted by the two tests the diff adds. My search found no other reader.
3. New row fact `runner_extensions` and `Files.RunnerExtensions`.
   - `parseRow`'s extension check, all the shipped rows and `docs/languages.md`: covered.
   - Test tables in other packages omit the key, which parses as empty: covered.
   - The literal rule in `pattern/PATTERN-language-table.md` and its scan: **not covered** (A3).
4. New method `Row.IsCodeFile`: one caller, `nocode.go`, and one test. Covered.
5. Test hub with no Go file (`test_integration_test.go`): the carry flow is covered by the added commit. The other `scopesHub` flows are seeded with Go and C# files.
6. PATTERN declarations: the round declares none, so none has to land. The commit has no `Pattern-Departure:` trailer, and I found nothing that needs one.
7. Commit message: its `Root-Cause:` trailer names the defect the diff removes, and it quotes no figures.

**Findings**

**A1 — LOW, consistency — `internal/gatecli/run.go:643`**
- **Summary:** a no-code tier prints two lines that give different causes.
- **Evidence:** `planTierRuns` prints "the repository holds no go code (.go), so tier0 has nothing to run" (`tiers.go:213`). The run then has no invocation and is not `buildOnly`, so `runListed` also prints "gate test: the scope is empty, so tier0 runs no command" (`run.go:642-643`). For a `finalize` key of scope `all`, the scope is whole and not empty. "The scope is empty" is also the wording of the inert-paths case (`internal/gatecore/scope.go:233`), so the second line points a reader at the wrong cause.
- **Fix direction:** carry the no-code state on `tierRun` and skip the empty-scope line for such a run.

**A2 — LOW, consistency — `docs/dotnet-hub.md:234`, also `:202` and `:227`, and `internal/gatecli/doc.go:265-267` and `:385-386`**
- **Summary:** statements about `carry: false` and `shared_build` tiers leave out the new exception, and one is a closed count that is now wrong.
- **Evidence:**
  - `docs/dotnet-hub.md:234` says "Three paths still skip or narrow a `carry: false` tier" and lists them. A repository with no code is now a fourth, since `case sc.noCode` precedes `tier.NoCarry` (`tiers.go:398-400`) and the new `tiers_test.go` row pins it.
  - `docs/dotnet-hub.md:202` says such a tier "always runs whole", and `:227` says it runs whole "under every scope form but explicit targets".
  - `internal/gatecli/doc.go:267` says the same as `:227`.
  - `internal/gatecli/doc.go:385-386` says a `shared_build` tier with no invocation takes its slots to run the build. Under `noCode` it runs no build.
  - The new "A repository with no code" section of `doc.go` states the rule but does not mention `carry: false`.
- **Fix direction:** add the exception to the `dotnet-hub.md` list without a count, and name `carry: false` tiers in the new `doc.go` section.

**A3 — LOW, consistency — `internal/langtable/literalscan_enforcement_test.go:65` (`rowLiterals`)**
- **Summary:** the new row fact is outside the scan that enforces the table's literal rule, and the rule document does not say so.
- **Evidence:** `pattern/PATTERN-language-table.md`, under "Literals", says a row's file-name facts are spelled only in the table and the code behind its kinds. It lists what the scan matches: source extensions, shell guard extensions, and build configuration names and extensions. `rowLiterals` collects those four and not `RunnerExtensions`, so a later `".js"` or `".fs"` literal in production code passes the guard. No current code breaks the rule: the only such literals are in `internal/typescriptimpact/resolve.go:19-22`, which is already exempt, and `internal/hubview/server.go:44`, a MIME type map for static files.
- **Fix direction:** add `row.Files.RunnerExtensions` to `rowLiterals`, exempt `internal/hubview/server.go` with that reason, and name runner extensions in the background file's list. Otherwise, state there that they are not scanned.

**Tool calls (5 of 6)**
1. Grep for `carry: false`, `shared_build`, `all_targets` and "runs whole" across docs, template, help and contracts: my context held only part of these statements.
2. Grep for runner-extension literals, a read of `literalscan_enforcement_test.go`, and a grep for readers of the two stderr lines: none was in my context.
3. Grep for gate calls without targets in tests: to find hubs with no code beyond the one the diff edits.
4. Grep of the four language hub guides, and of the docs for fresh-hub wording: not in my context.
5. Read of `docs/dotnet-hub.md:214-250`, `template.yaml:26`, `internal/gatecli/doc.go:255-270`, `internal/gateslot/doc.go:185-215`, the `gate test` help and `internal/hubview/server.go:36-50`: call 1 showed only single lines of these, or none.

I created no throwaway repository.
