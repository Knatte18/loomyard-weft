```yaml
lens: fix-code-consistency
outcome: reported
```

No findings in the F2 and F3 change set. I left the `internal/stencil` twin below unfixed; it isn't a finding, because its text agrees with `internal/stencil` and the review didn't name it. No throwaway repository was created.

Set checks, one per finding:
- **F2, old-wording search:** the repo-wide search for "one level deep" and "declares an include of its own" found no remaining reference to the old `internal/seatengine/table.go` message. The only other references to the old `internal/seatengine/table.go` wording are the two in `internal/stencil/stencil.go` below.
  - `internal/stencil/stencil.go:33` and `:118` still say "includes resolve one level deep". `internal/stencil/stencil_test.go:350` asserts "declares an include". This is the raw `stencil` package, which has no fragment resolution, so the text is correct there.
  - `docs/research/one-instruction-per-job.md:65` says "one level deep: a fragment may include engine blocks, but no other fragment". It was not read for this check. If the diff did not update it, it may disagree with the two-level rule that F2 cites. It should be checked against the summary's two-level claim.
- **F3, reader-list search:** the search for `DefaultEngine` readers covers a different set from the F3 comment. The F3 comment now lists no readers, so the hit list can't make it stale. Only `internal/shuttleengine/requires.go:47` has its own comment, and it is separate.
- **F2, test rows:** the `table_test.go` rows now match the new error texts, and the gate was green.

Tool calls:
1. Repo-wide grep for the old message wording, to find twins of the changed message and doc line that my context lacked.
2. Grep for `DefaultEngine` in non-test Go files, to confirm no other doc enumerates its readers.
