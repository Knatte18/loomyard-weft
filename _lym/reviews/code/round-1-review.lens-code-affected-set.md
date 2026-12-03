```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. I traced every reader of what the diff changes and checked whether the diff left any of them wrong.

**Per change, the set found and whether it is covered**

1. **The `What` text of `ConfigChangeDrafts` for the machine and local layers, and its unreadable-file branch** (`internal/hubevents/configchange.go:11-46`).
   - Callers:
     - `internal/configcli/events.go:44` passes `string(e.layer)`. The layer comes from `configcli.go:345,364,398,419` (local and machine) and from `configcli.go:179,270` and `hubwide.go:485,539` (worktree and default). The strings match `configengine.LayerMachine` and `LayerLocal`. Covered.
     - `internal/hubreconcile/events.go:67` passes `string(file.layer)`, which is `configengine.LayerLocal` for local files. Covered.
   - Tests asserting the old text: none. A search of `*_test.go` under `internal` and `cmd` for "in the … layer", "→" and the event `What` found only the new `configchange_test.go`. `configcli_integration_test.go:228-231,340-341` asserts only which commit and file, never the text. Covered.
   - Package doc `internal/hubevents/doc.go:31-34`: updated. Covered.
   - `pattern/PATTERN-hub-events.md:21-22`: updated. Covered.
   - `PATTERN.md:44` one-line entry: it says nothing about config values and needs no change. Covered.
   - `internal/configcli/doc.go:91-94` still reads "Each names the key, its old and new value, the layer and the session's actor." for writes on any layer, `--set`, `--unset` and editor save included. That is now false for the local and machine layers. **Not covered: finding 1.**
   - `internal/hubreconcile/doc.go:105-112` says nothing about values. Covered.
   - Stencils and specs: none mention config-change event content. Covered.
2. **The new test file `configchange_test.go`**: it sits in `hubevents_test` and is gated by `tiergate.Require(t, 0)`. Nothing outside the file reads it. Covered.
3. **Commit messages:** the `Root-Cause:` trailer on `26e43080d` names the defect: values were written whatever the layer. There is no `Pattern-Departure:` or `Loosened-Check:` trailer, and none is needed. Covered.
4. **Declared PATTERN changes:** the directive declares none. The background edit to `pattern/PATTERN-hub-events.md` lands, consistent with the code. Nothing to raise.

**Findings**

- **MEDIUM** · class `consistency` · location `internal/configcli/doc.go:93`
  - Summary: the `configcli` package doc still says every config-write event names the key's old and new value on any layer. After the diff, a local or machine layer event names no value, so the doc now contradicts the code.
  - Evidence: `internal/configcli/doc.go:91-93` ("A `--set`, `--unset` or editor save that succeeds on any layer records one hub event per changed key. … Each names the key, its old and new value, the layer and the session's actor.") against `internal/hubevents/configchange.go:39-42`.
  - Fix: reword line 93 so that only events of the tracked layers carry the old and new value, and those of the machine and local layers name the key and layer alone.

No throwaway repositories were created.

**Tool calls**

1. Searched Go and markdown files for event-text readers (`keys unreadable`, layer wording, `KindConfigChange`): the context lacked the readers and asserters beyond the two callers.
2. Listed test files touching hub events and config, searched for "→" in tests, and searched specs and stencils plus `PATTERN.md`: the context lacked the tests, stencils and `PATTERN.md` line.
3. Read the event-related lines of `configcli_integration_test.go` and the other test files: I needed to know whether they assert the event text.
4. Searched for event `What` assertions across tests: this confirmed no test asserts the old wording.
5. Searched docs for "old and new value": the context lacked package docs describing event content.
6. Read `internal/configcli/doc.go:85-100` and grepped `internal/hubreconcile/doc.go` for "event": I needed the exact doc text found by call 5.
7. Read `internal/hubreconcile/doc.go:105-112`: I needed its Events section in full. This was one call past the six-call cap.
