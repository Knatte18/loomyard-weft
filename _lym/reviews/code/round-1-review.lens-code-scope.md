```yaml
lens: code-scope
outcome: reported
```

Lens code-scope: trace each change in the diff to the goal points of the board entry.

**Decisions** (decision record alone; the board entry's `## Goal` has one goal point; the record has no `Added after Discussion` entries):
- G1: read `=""` as the empty string, or refuse it naming `key=` as the way to set an empty value. Built by C1. C2, C3 and C4 are forced by C1.

**Changes:**
- C1, `internal/configcli/configcli.go:215-228` `parseSetFlags`: a value of exactly `""` or `''` is rewritten to the empty string, and the split moves from `strings.SplitN` to `strings.Cut` with the same split-on-first-`=` behaviour. Traces to G1, which picks its first option.
  - The `''` spelling goes slightly past the literal `=""` in the goal. It falls under the goal's intent, an empty value written as a pair of quotes. It is no new scope.
  - The `strings.Cut` swap is an incidental refactor on the same lines. It changes no behaviour.
- C2, the `parseSetFlags` doc comment at `configcli.go:213-214`: forced by C1, since the comment documents the new behaviour.
- C3, the `buildConfigLong` help line at `configcli.go:621` and the `doc.go` line at `internal/configcli/doc.go:54`: forced by C1. The command's help and the package doc describing `--set` would otherwise be stale.
- C4, the `TestDispatchSetProfiles` doc line and its two new rows at `configcli_test.go:1399` and `1468-1477`: forced by C1 as the regression rows for the bug fix. They reproduce the scenario the board entry names, a profiles dotted `...plan.lenses` key.

**Per decision:** G1 is built by C1, with C2, C3 and C4 forced.

**Findings:** none. Every change traces to G1 or is forced by C1, and G1 is fully built. No `Pattern-Departure:` trailer is needed.

Tool calls: none. I created no throwaway repositories.
