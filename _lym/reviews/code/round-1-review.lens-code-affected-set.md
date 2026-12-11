```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. For each change in the diff, I traced what calls, reads, asserts or documents it.

**Affected set per change:**

1. **`releaseUnparkedRaddleParts` guard** — it now also skips a task whose after side carries a `Released` stamp (`internal/boardengine/raddlefile.go:259`).
   - Callers:
     - the direct write at `internal/boardengine/board.go:208`;
     - the new `releaseReplayedRaddleParts` at `raddlefile.go:299`.
   - Direct-write effect: none. The `"released"` key is output-only for upsert (`internal/boardengine/store.go:576`, refused at `queue_test.go:77`). A direct write's after side therefore carries the loaded stamp, which the existing `before.Released` check already skips. The one other in-write stamper is the queue move (`queue.go:155`), and it stamps only queued tasks, never drafts. The re-upsert of a removed slug keeps `Released` (`store.go:1281`), but that slug is new to `loaded` (`!existed`), so it was skipped before too.
   - Doc comment: "with no release stamp in either" matches the code.
   - Covered.

2. **New `releaseReplayedRaddleParts`** — its only caller is `replay.go:614`. Nothing else calls or asserts it. Covered.

3. **`FabricReplay.Apply` releases, stamps and counts a release as applied** — its doc comment (`replay.go:465-468`) is updated in the same diff.
   - Readers of the released state:
     - `autonomyengine/release.go:218` `offerDrafts` skips filed drafts. Once released, the part is no draft, so no change is needed there.
     - The `docs/overview.md:2453-2455` paragraph on draft offers still holds.
   - Hub events: a release records no hub event on the direct write either (`boardengine/events.go` records only intake close and replay loss/refusal), so the replay adds no gap. This is consistent with PATTERN-hub-events.
   - Covered.

4. **doc.go wording** — park-release paragraph at lines 319–323, replay paragraph at line 592.
   - I searched the repository for any remaining statement that the replay releases nothing or that such a part stays draft until released by hand. Hits:
     - unrelated "by hand" lines outside boardengine;
     - `dobbyengine/triage.go:335` and `docs/overview.md:2455`, which are about other actors.
   - The old wording about accepted gaps is gone everywhere.
   - Covered.

5. **Test harness `MkdirAll` for `originFiles`** — `replay_test.go:1153`. Existing rows write top-level files (`design-a.md`, `decision-a.md`) plus `storeJSONPath` at line 1075; an extra `MkdirAll` cannot change their outcome. Covered.

6. **New `logger` import** (`replay.go:32`) — this is the repository's logger package. No PATTERN entry restricts boardengine from it. Covered.

**Repository rules:**
- PATTERN-file-length: replay.go is 952 lines, raddlefile.go 503 and doc.go 607, all under the cap. No ratchet entry names these files.
- PATTERN-test-speed: the new cases are rows in the existing `TestFabricReplay` table, not new top-level tests.
- No PATTERN entry is declared for this round, so "Declared PATTERN changes landed" raises nothing.
- No stencil is changed.

**Commit messages and departures:** the one commit (8e3282b) carries no `Pattern-Departure:` trailer, and no difference from the board entry is explained by a PATTERN entry. The commit body states the commit-side "before" list in prose; whether that list is in scope belongs to the code-scope lens.

**Findings:** none. This lens found no member of the affected set left wrong by the diff.

Outside this lens, for the handler: the board entry describes closing a gap, which may or may not count as a "bug fix" under the rubric's `Root-Cause:` trailer bullet. No commit carries that trailer.

Tool calls:
1. Grep across the repository for stale "replay releases nothing" or "by hand" wording, and for the `"released"` key's writers. Context lacked a repository-wide search.
2. Grep of `pattern/`, `PATTERN.md` and `docs/` for replay rules, and for other statements of the direct-write-only rule. Context lacked the rule documents.
3. Grep of `docs/overview.md` for raddle and park wording, and of boardengine for hubevents use. Context lacked those readers.
4. Read of the `docs/overview.md` autonomy draft-offer paragraph, to confirm it still holds.
5. `wc -l` of the changed files, plus a search for ratchet entries, for PATTERN-file-length.

No throwaway repository was created.
