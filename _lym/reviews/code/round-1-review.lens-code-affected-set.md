```yaml
lens: code-affected-set
outcome: reported
```

I checked what the diff's changes force outside the lines they touch, with the code-affected-set lens.

**Per change, the set found and whether it is covered**

1. **`areaengine.Scope` removed** (`internal/areaengine/area.go`, old lines 74–77):
   - **Callers:** there are none in production code. The only caller was the removed `TestScopeNames` rows, which the diff replaces (`area_test.go:12-21`). Covered.
   - **Guard allowlist** (`cmd/lym/testonlycode_linux_test.go`): it has no `areaengine` entry, so no stale allowlist entry is left behind. Covered.
   - **Docs and specs:**
     - `internal/areaengine/doc.go` describes the per-process name form `lym-area-<hub key>-<kind>-<pid>.scope`. `ParseScope` and `IsScopeOf` still recognize that form, so the doc stays accurate. It never names `Scope`. Covered.
     - `docs/overview.md:414` says "scope names" in general and stays accurate.
     - The research docs and `_bolt/_lym/specs` hold no `areaengine.Scope` reference. Covered.
   - **Fixtures:** `internal/testkit/prockit/testdata/SOURCES.md` records cgroup lines of per-process scopes made with `systemd-run`. These are inputs for the parser and do not depend on the builder. Covered.
   - **PATTERN rules:**
     - `PATTERN-test-only-code` is the rule the change fixes. Its guard checks only functions. `ScopeKind`, `KindPane`, `KindRun` and `KindAttach` are a type and constants, and `scopeKinds` reads them (`area.go:41`). Production code reaches that list through `ParseScope` and `IsScopeOf`, which `inside.go:58,77-78,109` calls, and from there through `creelcli/cli.go:1055` and `hubregistry.go:93`. None of them trips the guard. Covered.
     - The rubric declares no PATTERN changes, so nothing is owed there.
2. **`strconv` import removed:** after the removal nothing in `area.go` uses it. Covered.
3. **`area.go` file header and the comment on the scope-name parts** (`area.go:1,21`): "the scopes made for it" and "an optional kind and pid" still describe the name forms the parser reads. Covered.
4. **Commit message** (`9017e1761`): it says the scope kinds stay because the parser reads them, and `area.go:98-118` bears that out. The commit carries no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer.
   - None is needed for the first two: no PATTERN departure, and the removed rows only covered the removed `Scope`.
   - The task fixes a failing guard, not a bug in behaviour, and removing the function removes the defect named in the commit message. Whether a `Root-Cause:` trailer is owed is the handler's call under the rubric's "Root cause" bullet. My lens does not raise it.

**Findings:** none.

**Tool calls:**
- One grep of `cmd/lym/testonlycode_linux_test.go` and of the repo plus `_bolt/_lym/specs` for `areaengine.Scope` or `Scope(hubKey`. My context lacked the guard's allowlist and the specs directory.

I created no throwaway repositories.
