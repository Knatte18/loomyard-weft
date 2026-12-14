```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. I checked every change in the diff for anything outside the touched lines that it leaves wrong.

**Per change, the set found and whether it is covered**

1. `followup_slug` marker added to `contracts/stencils/darn/darn-fragment-report.md`, filled by `reportPassage` (internal/darnengine/spec.go:261).
   - Covered: the stencil's header comment (line 2) now lists `followup_slug` among the filled markers.
   - Covered: `darn-template-write.md` lines 7 and 21 describe `report_directive` only and never list the fragment's own markers, so nothing there goes stale.
   - Covered: `contracts/stencils/stencils.go:76-80,1170` embeds and registers the fragment by name, and the marker change does not affect that.
   - Covered: the stencil has no engine blocks, so no per-engine variant needs the same edit.
2. The passage wording changed from "this task's slug followed by `-decisions`" to "`{{.followup_slug}}`, exactly as written here".
   - Covered: a grep of `.md`, `.go` and `.yaml` across the repository finds no other text that derives the note slug as task slug plus `-decisions`.
   - Covered: `docs/overview.md:2412-2416` describes the follow-up note without naming its slug, so it stays correct.
   - Covered: `internal/darnengine/doc.go:34` was updated in the diff.
   - Covered: the passage keeps every other rule (type label `feature`, the body's content, `set-deps`, "a later spawn rewrites the same note"). No rule is dropped or weakened, so the "Stencil wording" check passes.
3. New `followupNoteSuffix` const and `followupNoteSlug` func.
   - The only caller is `reportPassage`. Covered: `TestDarnSpec` has two rows for it (spec_test.go:164 and :173).
   - Nothing else derives the slug: there is no other `-decisions` literal in `.go` files.
4. New import edge `internal/darnengine` → `internal/boardengine`.
   - Covered: `PATTERN-leaf-packages` does not list darnengine as a leaf.
   - Covered: `boardengine` imports no darnengine (doc.go:306 says it imports no recipe package), so the edge makes no cycle. `go vet ./internal/darnengine` passed.
   - Covered: `internal/beamcli/mergeparent.go:137` and `internal/adoptcli/fixloop.go:99` already read `boardengine.MaxSlugLength` for the same kind of cut.
   - Covered: I found no import-graph test or rule naming darnengine.
5. Doc comments (`reportPassage`, `followupNoteSlug`, package doc).
   - Covered: they are consistent with the code. The cut rule, the trailing-hyphen trim and the suffix are all stated.
6. Rubric items.
   - "Declared PATTERN changes landed": the directive declares no changes, so nothing is raised.
   - "Commit messages and departures": the range holds one commit, 514d54d. It has no `Pattern-Departure:` trailer and nothing needs one. Its `Root-Cause:` trailer names the source defect: the stencil prescribed the slug as free text with nothing capping it to the limit.
   - "The repository's own rules": `PATTERN-code-conventions` asks for one named constant, and `followupNoteSuffix` is one. `PATTERN-stencil-ownership` is met, since the passage is read at call time via `readStencil` for the engine.

**Findings**

None.

**Tool calls**

1. Grepped `stencils.go` for the report fragment, the repository for follow-up-note and `followup_slug` mentions, and the Go code for other `report_index` fillers. My context lacked a repository-wide search for other readers of the passage.
2. Read the paragraph at `docs/overview.md:2405-2425`, the `DarnFragmentReport` registrations, and the header of `darn-template-write.md`. My context lacked their text.
3. Grepped for import-graph tests and rules naming `internal/darnengine`. My context lacked any dependency-rule check beyond the leaf-packages background.

I created no throwaway repositories.
