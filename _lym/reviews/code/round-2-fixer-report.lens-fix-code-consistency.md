```yaml
lens: fix-code-consistency
outcome: reported
```

Task: fix-code-consistency check of the F1 and F9 change set.

Findings whose set I left unchecked: none.

**LOW:** `_lym/landing/summary.md`, Design decisions: "The test runs at a task key only for a change that touches a tier5 `watch_paths` path, or under `--no-carry`".
- The "only" is false for a change that cannot be read. The same file's "What changes" section says "A change that cannot be read runs it whole, and so does `--no-carry` or a tier's `carry: false` at a key of those scopes".
- The PATTERN twin (`pattern/PATTERN-test-speed.md:221`) has no "only", so it is not false in the same way.
- Dropping "only", or adding the unreadable-change case, would make the two sections agree. The wording came from the review's proposed `fix`.

F9: I found no other site naming the release key by hand in a message. The new `ReleaseGateKeyName` agrees with its sibling helpers. The `docs/` and `pattern/` mentions are the `--gate release` command form, which is unaffected.

Tool calls (no throwaway repositories created):
- A grep for wording like "no task key" or "every task gate" across `.md`, `.go` and `.yaml`: my context did not show other sites repeating F1's old claim.
- A grep for the release key's spellings across `internal`, `tools`, `docs`, `pattern` and `cmd`: my context showed only the Go hits under `internal` and `tools`.
- A grep for upkeep and tier5 mentions in the benchmarks doc, the PATTERN file and `internal/farmlive`: my context showed only part of the PATTERN section.
