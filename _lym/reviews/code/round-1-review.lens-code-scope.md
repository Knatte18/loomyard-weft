```yaml
lens: code-scope
outcome: reported
```

Task: trace the diff's changes against the decision record's Goal points (code-scope lens).

**Decisions** (decision record alone, Goal under `_lym/discussion/decision-record.md:13`; the record has no `Added after Discussion` entries):
- G1: leave the sandbox suggestion out of the refusal when the module is `creel`. Built by C1, and C2 tests it.
- G2: name the exception in the overview's `internal/sandboxhub/` row. Built by C3.

**Changes:**
- C1: a new `module == creelconfig.Module` branch inside `!permitted` in `hubWriteRefusal` (`internal/configcli/hubwide.go:86-88`), plus one doc-comment line (`hubwide.go:72`). Traces to G1. The doc line is forced by C1, because the function's doc states its refusal behaviour.
- C2: a new `TestDispatchLayers` row, "default layer of creel is refused from a slug-named session without suggesting a sandbox listing" (`internal/configcli/configcli_test.go:1655-1664`). It is the test C1 forces, so it traces to G1.
- C3: the `docs/overview.md:427` row now has the clause "bar a write of the other hub's `creel` config". Traces to G2.

**Coverage:** every change traces to a goal point or is forced by one, and every goal point is built by at least one change. The commit (bb28e692) has no `Pattern-Departure:` trailer, and none is needed.

**Findings:** none.

**Tool calls:** none. My inherited context already had the decision record, the diff pieces, the commit log and the changed code.

**Throwaway repositories created:** none.
