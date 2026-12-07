```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check of the round-1 fix change set.

Unchecked findings: none among the set-premised ones (F1, F2, F3, F4, F7). F5 and F6 each concern a single site, with no set to search.

1. **LOW**: `internal/autonomyengine/doc.go:56` and `docs/overview.md:2317-2318`, both left unchanged by the F2 fix.
   - Summary: both still give "every draft member qualifies" as the whole condition for offering a project, but `planOffers` now also requires the project's own level to give the orch the release.
   - Evidence: `doc.go:56` reads "A task of any other project is offered only through its project, once every draft member qualifies." `overview.md:2318` reads "is offered only through its project, once every draft member qualifies." The changed `release.go` guard is `|| !unparked(project.Slug) || !offered(project.Slug)`, and only the `planOffers` doc comment was updated.

The other searches found nothing:
- **F7:** no "released line" or `releasedAhead` text remains in `contracts`, `internal` or `docs`.
- **F3/F4:** `autonomy-kind-draft-offer.md` is the only draft-release instruction that tells the orch how to set `depends_on`. `role-triage.md` and `autonomy-kind-triage.md` defer to the offer.
- **F1:** the "offered again only once its entry changes" text in `doc.go:59`, `overview.md:2323` and `relay.go:54` agrees with the carry-over.

Tool calls:
- One `grep` over `contracts`, `internal` and `docs` for the F7, F3/F4 and F1/F2 terms. My context held only the files the fixer opened, not the sibling sites.
- One `grep` with context on `internal/autonomyengine/doc.go` and `docs/overview.md`. Neither file had been read in my context.

No throwaway repositories created.
