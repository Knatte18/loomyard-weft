```yaml
lens: fix-consistency
outcome: reported
```

Task: check the change set against its surroundings for stale siblings or twins.

**LOW: the doc line is over the 120-character limit**
- Changed text: the `boardWriteDraft` doc comment in `internal/boardengine/events.go`, the line "A merge names each entry it removed as merged into the entry it upserted, and a merge that removed entries names that entry."
- Evidence: the line is about 124 characters of text, and the prose rule caps a line at 119. The sibling comment lines stay under it.
- Fix: break it before ", and" so each clause sits on its own line.

I found nothing else out of agreement.
- The `DigestGroup` doc no longer carries the exception sentences.
- The `ComputeDigest` doc ("An event naming no slug takes the slug the board gives its handle") still holds, because the leftover no-slug events now go to the no-entry group.
- `group` is now one-argument, and both of its call sites were updated.
- The summary's design-decision bullet now matches the code.
- The summary's other bullets (the "Digest grouping" bullet, the "Tests" section) stay true.
- `TestComputeDigest` holds no event with a handle and no slug that the board lacks, so `wantNoEntry` is unaffected.
- `RenameInWriteText` and `MergesInWriteText` still share the separator constants.

Further tool calls: none. My context already held every changed file.
