# Make the pattern rules and the code agree where they differ

The rules in `pattern/` and the code disagreed at a number of places.
Where the code is right, the rule now names the exception or drops the wrong wording.
Where the rule is right, the code is corrected.

## Code changes

- The action runner no longer removes its own process record on exit, since no process removes its own record.
  The record stays until a prune removes it.
- `CheckReviewRound` parses a review's frontmatter once, through the same `parseReviewHeader` that `ParseReview` uses.
- `TestFarmRunRoute` gets a `//lym:only` marker, and `TestNetworkModule_ImportsKeepTheModuleAndItsLayersApart` a `//lym:watch` marker.

## Rule changes

The rules that gain exceptions or narrower wording are those on config loading, cwd resolution and `Geometry` construction,
dobby starts, fabric destruction and tests, the gate farm's TCP use, the language table, the orch pane,
one-repository hubs, test kits and process starts, and tolerant records.
`PATTERN.md` follows for cwd resolution.

Comments that restate these rules, or had gone stale, are corrected in package docs, guard tests,
`internal/loomengine/config.go`, the recipe files and a `loomrecipe` test fixture.

## To check by hand

- `TestConfigStrictness_PinnedCallSiteSets` and `TestFarmRunRoute` in `cmd/lym` were not run.
  Run them with `go test ./cmd/lym -run '^(TestConfigStrictness_PinnedCallSiteSets|TestFarmRunRoute)$'`.
- `internal/cliwire/doc.go` and `internal/burlerengine/doc.go` are reworded on who constructs a `Geometry` struct.
  Check that no other package doc still says `hubgeom` and `standalonegeom` are the only constructors of every such struct,
  which the exceptions in `pattern/PATTERN-cwd-resolution.md` would contradict.
- `pattern/PATTERN-cwd-resolution.md` lets `fabricengine` call `lymcwd.Resolve` itself.
  Check that this is the intended design, rather than having its callers resolve the cwd.
- Check that section Cwd Resolution Invariant of `docs/overview.md` agrees about `lymcwd`
  with `docs/shared-libs/lymcwd.md` and `pattern/PATTERN-cwd-resolution.md`.
  The overview is unchanged here.

## Merge danger

**Door:** two-way
**Blast radius:** actions
