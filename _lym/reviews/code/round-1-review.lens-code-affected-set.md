```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set — what the changed `Prune` signature, prune output, store lifetime and report behaviour force outside the touched lines.

**Affected set per change**

- **`Board.Prune` now returns `PruneResult` instead of `[]string`.**
  - Covered: callers `boardcli/cli.go`, `battencli/land.go` and `cleanupcli/segments.go`.
  - Covered: tests `board_test.go`, `runlock_test.go` and `raddleproposal_test.go`; `park_test.go`, `decision_test.go` and `board_test.go:626,745` discard the result.
  - `battenshed/land.go` calls it through the `landDeps` closure and is unaffected.
- **`lym board prune` output gains the `raddle_stores` key.**
  - Covered: `boardcli` help Long text.
  - `boardcli/verbs_test.go:273-296` reads only `removed` and `applied`, so it still holds.
  - No stencil parses the prune output.
- **`lym cleanup`'s board segment now deletes raddle stores as well.**
  - Not covered: `cleanupcli/segments.go` lists only `removed`.
  - Not covered: `cleanupcli/doc.go:7` says the dry run lists "what `--apply` would remove", and `cleanupcli/cli.go:40` help still reads "done board entries".
  - `cleanup_integration_test.go:187` reads `removed` only, so it still holds.
- **The store's lifetime changed: prune now removes it.**
  - Covered: `boardengine/doc.go:442-443`, `RaddleProposal` doc, `docs/overview.md:511-512`, and the `boardcli` `raddle` help and its refusal text.
  - Imprecise: `boardcli/doc.go:84`.
  - Still valid: `loomcli/raddlehandoff.go:25` (`lym board raddle` for an open beam project, whose slug is in Filed, so the store is kept) and `contracts/stencils/raddle/raddle-template-agent.md:98` (live draft tasks, store kept).
  - Dated studies under `docs/research/raddle/` are not judged.
- **`lym report raddle` now reads stores from history.**
  - Covered: `reportcli/raddle.go` Long, `reportengine/doc.go`, `docs/overview.md:984` and the `ComputeRaddle` doc.
  - `docs/overview.md:337` stays true.
- **PATTERN entries.**
  - `PATTERN-hub-events` asks for an event only for "every board write that changes an entry" (`pattern/PATTERN-hub-events.md:28`), so a prune that removes only stores needs none.
  - `PATTERN-sole-parsers`: the report reads `store.json` through `boardengine.ParseRaddleStoreEntry`.
  - No declared PATTERN changes, so nothing to land.
- **Commit messages.**
  - No `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers, and none is required.
  - Subject style is checked under the findings.

**Findings**

1. **MEDIUM · consistency · `internal/cleanupcli/segments.go:95-101`**
   The `lym cleanup` board segment calls `board.Prune(apply)`, which now deletes raddle stores, but it reports only `removed`. Its dry run therefore hides store deletions that `--apply` performs.
   This contradicts `cleanupcli/doc.go:7` ("lists, per segment, what `--apply` would remove"). The help at `cleanupcli/cli.go:40` ("board  done board entries (lym board prune)") is stale too.
   `lym board prune` prints `raddle_stores` (`boardcli/cli.go:382`), and the landing logs them (`battencli/land.go:178`).
   Fix: add `"raddle_stores": pruned.RaddleStores` to the segment's map and update the help line.

2. **LOW · consistency · `internal/boardcli/doc.go:84`**
   "Prune removes the store with the last entry the Sketch filed." is not the rule the code applies. `offBoard` (`boardengine/raddlestore.go:70-83`) also waits for the Sketch's own entry, which can outlive the filed parts. It also removes a store whose entries left by remove, merge or rename, with no prune of a filed entry.
   It also disagrees with the doc lines this diff changed: `boardengine/doc.go:442` and the `boardcli` help ("until prune leaves neither the Sketch nor any entry it filed on the board").
   Fix: reword to "Prune removes the store once neither the Sketch nor any entry it filed is on the board."

3. **NIT · consistency · commit `803c0d186`**
   - **Subject style:** the subject "fix: read the removed slugs from the board prune result in the cleanup board segment" uses a `fix:` prefix. None of the last 300 subjects on `main` uses one; they use a `&lt;module&gt;:` prefix or a plain sentence. The repository documents no commit-subject convention, so this is NIT only.
   - **Unbuildable first commit:** this commit repairs a call site that `51d93e80f` left uncompiled, so `51d93e80f` alone does not build `internal/cleanupcli`.

Tool calls:
1. grep for docs, stencils and code that claim the store outlives prune — the manifest held no doc search beyond the diff.
2. grep for readers of `lym board raddle` and `lym board prune` output in stencils, code and tests — the manifest lacked the output's readers.
3. Read `cleanupcli/doc.go` and the `cli.go` help — to check the cleanup segment's documented dry-run promise.
4. grep `pattern/PATTERN-hub-events.md` and the pattern files for raddle — the manifest held no pattern background.
5. grep package docs for prune — to find docs describing what prune removes.

No throwaway repositories created.
