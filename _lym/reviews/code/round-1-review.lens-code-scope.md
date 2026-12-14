```yaml
lens: code-scope
outcome: reported
```

Task: trace the diff's changes to the decisions in the answer key (code-scope lens).

**Decisions.** The answer key is the decision record alone. Its `## Goal` holds one goal point, and the record has no `Added after Discussion` entries.
- **G1:** make the prescribed follow-up slug fit the board's 32-character limit. The entry allows two routes: shorten the suffix or define a truncation, or cap task slugs so the suffixed form always fits. Its "why abnormal" clause adds that whatever looks the note up by the prescribed slug must find it.

**Changes and what they trace to.**
- **C1** — `internal/darnengine/spec.go`: the new `followupNoteSuffix` constant, the new `followupNoteSlug` function, and the `followup_slug` value that `reportPassage` fills in (diff 002 lines 29–31, 50–53, 61–69). Traces to G1 through its first route: it defines a truncation, so every task slug gets a note slug of 32 characters or fewer.
- **C2** — `contracts/stencils/darn/darn-fragment-report.md`: the passage now names `{{.followup_slug}}` "exactly as written here" in place of "this task's slug followed by `-decisions`", and its header comment lists the new marker (diff 001 lines 8, 17). Traces to G1: this is the prescription the entry calls out, and it now matches the computed slug.
- **C3** — the `reportPassage` doc comment line in `internal/darnengine/spec.go` (diff 002 line 39). Forced by C1.
- **C4** — the package doc line in `internal/darnengine/doc.go` (diff 002 line 9). Forced by C1, because the package doc describes the follow-up note's slug.
- **C5** — `internal/darnengine/spec_test.go`: the `longSlug` constant, the extra assertion on the existing report row, and a new row (diff 002 lines 82–104). Forced by C1 as the test of the traced change.

**Decisions and the changes that build them.**
- **G1:** built by C1 and C2, supported by C3, C4 and C5. The lookup clause also holds. The only place that states the slug is the stencil, which now carries the computed value. The handler's earlier search for `-decisions` across contracts, internal, docs and cmd found no other source that derives or looks up the note by the old task-slug-plus-`-decisions` form.

**Findings:** none. Every change traces to G1 or is forced by one that does, and G1 is fully built. No commit in the range has a `Pattern-Departure:` trailer, and none is needed.

Tool calls: none. The inherited context already held the diff, the decision record, the board entry, the commit log, the full stencil and the repo-wide `-decisions` search. No throwaway repository was created.
