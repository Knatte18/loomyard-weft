```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens, which traces each change in the diff to the goal points of the T17 board entry.

**Decisions.** The answer key is a decision record alone. Its goal points come from `## Goal`. The record has no `Added after Discussion` entries.
- **G1:** write the arbiter records (`attempt.json`, envelope and in-flight marker) through `fsx.AtomicWriteBytes` instead of the truncating `os.WriteFile` in `writeArbiterJSON`.
- **G2:** write and restore the decision record through `fsx.AtomicWriteBytes`. This covers `writeRecord` (`decision.go:1797`), the rollback at `decision.go:1627-1629`, which goes through `writeRecord`, and `restoreRecord` (`decision.go:893-900`).

**Changes and what each traces to**
- **C1:** `writeArbiterJSON` writes through `fsx.AtomicWriteBytes` and drops its own `os.MkdirAll`. Its doc comment gains a line saying it replaces the file whole (`internal/loomengine/arbiter.go:398-409`). Traces to G1. Dropping `MkdirAll` is forced, because the helper creates the directory itself (`internal/fsx/fsx.go:53`). The import of `fsx` is forced.
- **C2:** a new `TestArbiterAttempts` subtest checks that a rewrite of `attempt.json` replaces the file whole (`internal/loomengine/arbiter_test.go:+154-178`). It is forced by C1, as the test of the fix.
- **C3:** the `writeRecord` closure in `newDecisionDeps` now calls `fsx.AtomicWriteBytes` (`internal/loomcli/decision.go:1797`). Traces to G2. Every rollback that calls `deps.writeRecord` at 1627, 1628 and 1685 now writes atomically through it. The rewritten doc comment on the `writeRecord` field (`decision.go:345`) and the `fsx` import are forced.
- **C4:** `restoreRecord` now calls `fsx.AtomicWriteBytes` and its doc comment is updated (`decision.go:894-897`). Traces to G2.
- **C5:** `TestRestoreRecordReplacesTheFileWhole` (`internal/loomcli/decision_test.go:+42-65`) is forced by C4, as the test of the fix.
- **C6:** the doc comment of `decisionParentUnresolved` is folded from two lines into one, with no change in meaning (`decision.go:867`). This is forced, not a goal point. `cmd/lym/filelength_test.go:44` caps `internal/loomcli/decision.go` at 2154 lines, the file is exactly 2154 lines, and the ratchet lets a listed file only shrink. The new `fsx` import adds one line, and this fold takes one away. PATTERN-file-length requires the offset, so no `Pattern-Departure:` trailer is needed. The change description states the reason under Design decisions.

**Decisions and the changes that build them**
- **G1:** C1, tested by C2. All three records go through the helper: `WriteArbiterAttempt`, `WriteArbiterEnvelope` and `WriteArbiterMarker` all call `writeArbiterJSON` (`arbiter.go:109-110, 304-305, 376-377`). The applied and overridden marks and `prompt.md` keep their plain writes. G1 names only the three JSON records that go through `writeArbiterJSON`, so leaving those alone is within scope.
- **G2:** C3 and C4, tested by C5. The rollback at 1627-1629 is covered through C3, and the amendment restore paths through C4.

**Findings**

None. Every change traces to G1 or G2 or is forced by a change that does, and both goal points are fully built.

Tool calls:
1. A grep for `loomcli/decision.go` outside `_lym` and `.lym`. My context did not show whether the file-length ratchet lists `decision.go` and at what cap, which I needed to judge whether C6 is forced.

I created no throwaway repositories.
