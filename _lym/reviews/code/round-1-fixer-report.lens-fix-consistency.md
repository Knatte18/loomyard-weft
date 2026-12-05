```yaml
lens: fix-consistency
outcome: reported
```

Findings:

1. LOW — `_lym/landing/summary.md:9`: the summary still says a package target is read as "the files the change touches". Both stencils now say "the files the card's text says it changes, found by listing the package's directory before that read when the card names none". The fixer reworded the `Uses:` bullet at line 11 and added the package sentence under it, but left line 9 as it was. The summary now describes the package-target read two ways. Evidence: the grep above hits line 9, and no stencil contains the old wording any more.

2. LOW — `_lym/landing/summary.md:22`: the Design decisions bullet still says "what the card changes up front, what it uses on demand". That is the "only when an edit needs it" timing finding F1 removed. The stencils now read `Uses:` spans in the card's one up-front message. Evidence: line 22 of the summary, against the new `Uses:` sentence in both stencils.

The other twins agree. The Weaver and Webster step 2 sentences match, the Webster header at line 8 matches step 2, and the `lym quarry resolve` line is unaffected. The fslink line is now byte-identical to main's.

Tool calls (1 of 6):
- `grep` over `contracts`, the summary and `internal/heddleengine` for the old phrases: to find stale twins of the reworded sentences, which my context did not show.

No throwaway repositories were created.
