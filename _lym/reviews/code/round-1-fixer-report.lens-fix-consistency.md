```yaml
lens: fix-consistency
outcome: reported
```

fix-consistency lens: checked whether the changed text agrees with its siblings and whether any twin of a changed claim was left unchanged.

1. **LOW**: a twin was left unchanged in `internal/gatecli/doc.go:880`.
   - Changed text: the `lym gate report` help in `internal/gatecli/report.go` now ends "The fixer tally reads the archive tags the records repository or its origin holds, fetching the commits only origin holds. It takes no slot and changes no branch or tag."
   - Summary: the package doc's twin paragraph on the same verb still says "The verb carries the operator audience annotation, takes no slot and changes nothing." It also says the fixer tally "reads each archive tag and records branch of the slug", with no mention of the origin fetch.
   - Evidence: `internal/gatecli/doc.go:877-880`, the "Inside a hub, `fixers` tallies…" paragraph ending "…takes no slot and changes nothing." That is the same write-nothing claim F1 removed from the help text and the file header.

2. **LOW**: two sibling texts no longer match how the code fetches after F2 and F3.
   - Changed text: the fetch and origin branches of `RecordsArchiveTags`.
   - The `Open` doc at `internal/reportengine/source.go:60,63` says it fetches "the commits only origin holds", and that "a failed listing or fetch" is an error. After F3 only the missing commits are fetched. After F2, a failed read of origin's config is also an error.
   - The new help texts (cli.go, fixers.go, raddle.go, cost.go, digest.go, timing.go) say the same "fetching the commits only origin holds".
   - Summary: none of these texts is wrong in a way that misleads a caller. `Open`'s error sentence is the only one that names fewer failure kinds than its callee now returns, so a reader would notice it.
   - Evidence: `internal/reportengine/source.go:59-63`, compared with the new `RecordsArchiveTags` doc "a failed read of the origin's config, ls-remote or fetch is returned".

No throwaway repositories were created.

Tool calls:
- grep of the gatecli, retrocli and reportengine docs and of `docs/overview.md` for remaining read-only or writes-nothing claims. My context had only the files the fixer read.
- read of the `lym gate report` paragraph in `internal/gatecli/doc.go` and of `Open`'s doc in `internal/reportengine/source.go`. Neither file was in my context.
