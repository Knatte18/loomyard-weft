```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. I checked everything that calls, reads or describes each change in the diff.

**Per change, what reads or describes it, and whether the diff covers it**

1. **`impactedFor` and `targetsFor` signatures (new `joined` parameter).** Callers are `targets.go:133`, `targets.go:176` and `targets_test.go:272`. All three are updated, so this is covered.
2. **`DeriveChangedTargets` behaviour (embed-test packages now join the set).** Readers of this behaviour:
   - `gatecli/scope.go:416`, the only caller, through `derive`. Covered.
   - `impactset/doc.go`, `targets.go` doc, `gatecli/doc.go:241` and `gateslot/template.yaml:37` (the darn-write/code-burler-fix text). All updated, so covered.
   - `gateslot/tiers.go:188`, the `ScopeOwn` doc: "runs the packages the diff from the merge base changes, without the packages that depend on them". Not updated.
   - `gatecore/scope.go:457`, the stderr line "has scope own, so it runs the changed packages alone". Not updated.
   - `gatecli/scope.go:272` and `:281`, doc comments saying "the set is the changed packages alone" and, for low-risk, "That key then runs the changed packages alone". Not updated.
   - `gateslot/template.yaml:77` ("narrows a gate key of scope diff ... to the changed packages alone") and `docs/overview.md:1448`, the low-risk narrowing. Not updated. The summary itself claims `gate.risk.low_paths` narrowing gets the new behaviour too.
   - `pattern/PATTERN-test-speed.md:65` only lists the scope `own` per key, so it is not stale. Covered.
3. **New file `assets.go`.**
   - PATTERN-file-length: 208 lines, fine.
   - PATTERN-test-only-code: reachable via `DeriveChangedTargets` → `gatecli`, fine.
   - PATTERN-code-conventions: the directive string is the named constant `embedDirective`, fine.
   - PATTERN-sole-parsers: Go source and `//go:embed` are not listed formats, fine.
4. **`derive_integration_test.go` subtest and `targets_test.go` nil argument.** No existing expectation is changed and nothing is loosened, so no `Loosened-Check` trailer is needed. Covered.
5. **Commit message.** The `Root-Cause:` trailer names the defect the diff removes: the changed embedded file mapped to its embedding package alone. There is no `Pattern-Departure:` trailer and none is needed. Covered.
6. **Stencil wording and declared PATTERN changes.** The diff changes no stencil and the directive declares no PATTERN change, so nothing applies.

**Findings**

- **LOW, consistency** — location `internal/gatecore/scope.go:457`. The diff leaves several descriptions of scope `own` and low-risk narrowing saying "the changed packages alone", though the embed-test packages now join that set. The stale members are:
  - the printed stderr line at `internal/gatecore/scope.go:457`;
  - the `ScopeOwn` doc at `internal/gateslot/tiers.go:188`;
  - the `gatecli/scope.go` doc comments at lines 272 and 281;
  - the low-risk narrowing text at `internal/gateslot/template.yaml:77` and `docs/overview.md:1448`.

  The stderr line matters most: on a call where an embed-test package joins, it misreports what the call ran.
  Evidence: `internal/gatecore/scope.go:456-457`, `internal/gateslot/tiers.go:188`, `internal/gatecli/scope.go:272,281`, `internal/gateslot/template.yaml:77`, `docs/overview.md:1448`.
  Fix: add the embed-test exception to each site, as the diff did at `gatecli/doc.go:241` and `template.yaml:37`.

No throwaway repositories were created.

Tool calls:
1. grep for scope own and "changed packages alone" across code, docs and pattern: to find every description of the changed behaviour, which my context lacked.
2. Read `gatecore/scope.go:450-460`, `gateslot/tiers.go:185-191`, `gatecli/scope.go:270-284`, and grep of the pattern backgrounds and docs: to read the matched sites in full.
3. Read `PATTERN-test-speed.md:55-72` and `docs/overview.md:1438-1452`: to judge the scope table and the overview's gate text.
4. grep of `PATTERN-sole-parsers.md`: to check whether Go source or embed parsing is a listed sole-parser format.
