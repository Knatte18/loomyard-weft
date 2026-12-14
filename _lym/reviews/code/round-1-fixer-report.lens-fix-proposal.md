```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the proposals the fixer carried out for F1 (hash tail) and F2 (rune-boundary cut).

no findings

What I tried against the two proposals:
- **Length rule:** `validateSlugLength` counts bytes, as `followupNoteSlug` does, so the cut slug stays within the limit for ASCII and non-ASCII task slugs.
- **Consumers of the old `<task>-decisions` shape:** the stencil tells the writer to use `{{.followup_slug}}` exactly as written, and my search turned up no code that rebuilds the note slug from the task slug.
- **F1's collision cases:** two task slugs sharing a cut now get different tails, and a long slug ending in `-decisions` no longer yields itself.

Tool calls (I created no throwaway repository):
1. Searched `contracts`, `docs` and `internal` for other statements of the slug, and `boardengine` for its length rule; neither was in my context.
2. Read `darn-fragment-report.md` and `validateSlugLength`; the fixer had not opened either.
