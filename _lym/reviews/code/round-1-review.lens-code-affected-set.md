```yaml
lens: code-affected-set
outcome: reported
```

The `code-affected-set` lens found no members of the affected set left wrong, so there are no findings. I created no throwaway repository.

**Per change, the set found:**

1. **Merge event wording** (`events.go:208-212`, `merged <handle> <slug> into <slug>` replacing `removed …` for a merge):
   - Readers: `MergesInWriteText` (new), and `slugsAfterRenamesAndMerges` (`digest.go:202`) calls it. Covered.
   - Tests: `TestBoardWritesRecordEvents` (`events_test.go:152-176`) pins the new text with literals. Covered.
   - No other test asserts a merge event's text. The `removed T<n>`/`B<n>` grep over `internal` and `cmd` hits only `digest_test.go:106`, a hand-written plain-removal event that is still valid. `boltreplay_integration_test.go:317` writes arbitrary `What` text and does not depend on the wording. Covered.
   - Docs: the `boardengine/doc.go:467` line was added. `hubevents/event.go:25` (`KindBoardWrite` … "created, changed or removed") is still accurate, since a merged entry is removed. Covered.
   - Rules: PATTERN-sole-parsers lists the event record's parser as `hubevents.ReadSpan`, which governs the file, not a line's `What` text. `MergesInWriteText` sits beside its writer, like the existing `RenameInWriteText`. Not violated.
2. **Merge event entry** (`events.go:221-223`, the upserted entry named): its readers are the digest grouping by `Entry.Slug` and `hubevents.Entry`. No test elsewhere asserts that a merge event's entry is empty. Covered.
3. **`mergeResult` replacing the `Task` result inside the write section** (`board.go:197-199, 390-403`):
   - Callers of `Board.MergeTasks` still get `Task`: `boardcli/cli.go:1273` and the boardengine tests (`queue_test`, `slugrule_test`, `decision_test`, `runlock_test`, `taskguard_test`, `draft_test`, `board_test`, `raddlefile_test`, `siblings_test`, `intakeguard_test`).
   - `writeReportingSiblings` (`siblings.go:119`) passes the result through without a type assertion.
   - No caller still asserts the old type. Covered.
4. **`slugsAfterRenames` renamed to `slugsAfterRenamesAndMerges`**: the one caller is `digest.go:144`. No reference to the old name is left in `internal` or `cmd`. Covered.
5. **`DigestGroup.Handle` now empty for a gone or done entry** (`digest.go:123-133`):
   - Readers: `digestmarkdown.go:27` builds the heading with `TrimSpace(Join(Handle, Slug))`, so an empty handle yields the slug alone. The JSON tag is `omitempty`, and `reportcli/digest.go` has no handle logic. Covered.
   - Tests: `digest_test.go` updates `wantBeta`/`wantGone` to an empty handle. No markdown digest test exists to update. Covered.
   - Docs: `DigestGroup` doc (`digest.go:47-49`), `ComputeDigest` doc (`digest.go:96`) and `reportengine/doc.go:154-155` are updated. `docs/overview.md:940` and the `report digest` help (`reportcli/digest.go:43-50`) say nothing about handles. Covered.
6. **Commit messages and departures:** both commits in the range carry a `Root-Cause:` trailer naming the defect the diff removes. There are no `Pattern-Departure:` or `Loosened-Check:` trailers. The changed expected handles in `digest_test.go` follow the behaviour change and do not loosen the check. Covered.
7. **Declared PATTERN changes:** the directive declares none. **Stencil wording:** the diff changes no stencil. Neither rule applies.

Tool calls:
- Grepped for plain-removal event text and for readers of the digest and event text: the manifest had no repo-wide consumer search.
- Grepped the integration tests, `reportcli` digest, overview docs and the report test list for assertions on event text or handles: they were not in context.
- Read `docs/overview.md` around the digest entry, the `report digest` help text and the `hubevents` docs to check their wording: not in context.
- Grepped the PATTERN-sole-parsers and PATTERN-hub-events backgrounds for which parser owns the event record: not read in step 1.
