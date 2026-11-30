# Card 2 — stencil-source

**Create:**
- `plan:internal/fabricengine#CommitExistsAt` -> `func CommitExistsAt(worktreePath, sha string) bool`
- `plan:internal/fabricengine#IsAncestorAt` -> `func IsAncestorAt(worktreePath, ancestor, descendant string) (bool, error)`
- `plan:internal/fabricengine#PathRevisions` -> `func PathRevisions(repoDir, relPath string) ([]string, error)`
- `plan:internal/fabricengine#FileAtRevision` -> `func FileAtRevision(repoDir, rev, relPath string) (data []byte, found bool, err error)`
- `internal/stencilsource/doc.go`
- `plan:internal/stencilsource#StencilSource` -> `func StencilSource(worktreePath, sourceDir string, running buildvcs.Identity) stencilstore.Source`
- `plan:internal/stencilsource#StencilBaseByStamp` -> `func StencilBaseByStamp(hub, name, stampHash string) (base []byte, rev string, found bool, err error)`
- `plan:internal/stencilsource_test#TestMain` -> `func TestMain(m *testing.M)`
- `plan:internal/stencilsource_test#TestStencilSource_BuildAncestryFollowsTheRevision` -> `func TestStencilSource_BuildAncestryFollowsTheRevision(t *testing.T)`
- `plan:internal/stencilsource_test#TestStencilBaseByStamp` -> `func TestStencilBaseByStamp(t *testing.T)`

**Extends:**
- `internal/fabricengine/doc.go`

**Edit:**
- `internal/stencilcli#Command`
- `internal/stencilcli#runDiffOne`
- `cmd/lym#seedStencils`
- `cmd/lym#seedStencilsAt`

**Delete:**
- `internal/fabricengine#StencilSource`
- `internal/fabricengine/stencilhistory.go`
- `internal/fabricengine/stencilhistory_integration_test.go`
- `internal/fabricengine_test#TestStencilSource_BuildAncestryFollowsTheRevision`

**Uses:**
- `internal/fabricengine#CommitSeededStencils`

**Intent:** Move fabric's two uses of `internal/stencilstore` out of fabric into the new package `internal/stencilsource`, a package above fabric that `internal/stencilcli` and `cmd/lym` import, over path-taking reads fabric adds for it (D13, Exports).
After this card no production or test file of `internal/fabricengine` imports `internal/stencilstore`.

**Fabric's reads.** They sit in `internal/fabricengine/warpforward.go` beside `HeadContains`, which already takes a path; each is read-only, takes no `*Mutations` and holds no rule.

- `CommitExistsAt` reports whether the repository at `worktreePath` holds the commit `sha`, through `gitrepo.Repo.SHAExists`; an invalid SHA or a failed read reports false, as `Fabric.CommitExists` does.
- `IsAncestorAt` reports whether `ancestor` is an ancestor of `descendant` there, through `gitrepo.Repo.IsAncestor`, returning its error unchanged.
- `PathRevisions` lists the revisions that touch `relPath` in the repository at `repoDir`, newest first, through `gitrepo.Repo.PathRevisions(relPath, 0)`.
- `FileAtRevision` returns the bytes of `relPath` at `rev` through `gitrepo.Repo.FileAtRevision`.
  A path the revision does not hold returns `nil, false, nil`, so a caller needs no `gitrepo.ErrPathNotAtRevision`; any other error is returned with `found` false.

`internal/fabricengine/doc.go` gains one paragraph after the one that names `HeadContains`'s kept answer: it names the four reads as the path-taking reads a package above fabric reads git through.

**`internal/stencilsource`.**

- `StencilSource` is today's `fabricengine.StencilSource`, body and doc comment unchanged in behaviour.
  Its ancestry reads go through `fabricengine.CommitExistsAt` and `fabricengine.IsAncestorAt` on `worktreePath`, in place of `gitrepo.New(worktreePath).SHAExists` and `IsAncestor`; its Build read stays `fabricengine.HeadContains`.
  Its log lines name `stencilsource:` in place of `fabricengine:`.
- `StencilBaseByStamp` is today's `fabricengine.StencilBaseByStamp`.
  It joins `fabriclayout.StencilsSubtreeRel()` with `stencilstore.RelPath(name)`, lists the path's revisions through `fabricengine.PathRevisions(fabriclayout.BoltDir(hub), relPath)` and reads each through `fabricengine.FileAtRevision`, skipping a revision that does not hold the path, exactly as today's loop skips `gitrepo.ErrPathNotAtRevision`.
  Its error texts name `stencilsource:` in place of `fabricengine:`.
- `doc.go` says the package builds the stencil seed pass's source and finds a stencil's shipped default by its stamp, reading git only through fabric's path-taking reads, and that it sits above fabric so that `internal/stencilstore`'s many importers never reach fabric.
- It imports `internal/fabricengine`, `internal/fabriclayout`, `internal/stencilstore`, `internal/buildvcs` and `internal/logger`, never `internal/gitrepo` or `internal/gitexec`.

Callers retarget from `fabricengine.` to `stencilsource.`: `stencilcli.Command` (its `StencilSource` calls), `stencilcli.runDiffOne` (`StencilBaseByStamp`), `cmd/lym`'s `seedStencils` and `seedStencilsAt` (`StencilSource`).
The search `grep -rn 'fabricengine\.StencilSource\|fabricengine\.StencilBaseByStamp' --include=*.go .` finds these and nothing else, and returns nothing after the card.

**Tests.** They move with the code under D12, keeping their tier1 and their assertions:
`TestStencilSource_BuildAncestryFollowsTheRevision` leaves `internal/fabricengine/warpforward_integration_test.go`, and `TestStencilBaseByStamp` with its three subtests leaves `internal/fabricengine/stencilhistory_integration_test.go`, which is deleted.
Both go to `internal/stencilsource`'s external test package, whose `TestMain` runs `tmuxkit.Main` as `PATTERN-test-isolation` asks.
`TestStencilBaseByStamp` keeps seeding its revisions through `fabricengine.CommitSeededStencils`.
Each is the one test of its function; neither is duplicated elsewhere, so both are kept.
`TestStencilBaseByStamp` gains one subtest, `SkipsARevisionThatDeletedTheStencil`:
it seeds an older default, commits the stencil file's deletion in the Bolt checkout, seeds a newer default,
and asserts that the older seed's stamp is still found with the older bytes and that seed's revision.
`PathRevisions` then lists the deleting revision, which does not hold the path, so `FileAtRevision` answers not found there and `StencilBaseByStamp` skips it.
They are also the tests of fabric's four new reads, through the only package that calls them:
`TestStencilBaseByStamp` reaches `PathRevisions` and `FileAtRevision`, the new subtest's revision that does not hold the path included, and the ordering table of `TestStencilSource_BuildAncestryFollowsTheRevision` reaches `CommitExistsAt` and `IsAncestorAt`, so the reads take no test of their own.
`warpforward_integration_test.go` drops the `internal/stencilstore` import, and `warpforward.go` its import and its `StencilSource` paragraph of the file comment.
`internal/fabricengine/stencilhistory.go` goes whole, with its file comment about `internal/stencilcli` and `internal/gitrepo`.

`internal/stencilsource` is not in `PATTERN-fabric-boundary`'s owner set and spells no side name.
It adds nothing to a tier0 run.

**ImpactSummary:** four read-only exports join `internal/fabricengine`, two exports move to a new package; four production callers in `internal/stencilcli` and `cmd/lym` retarget, and two tier1 tests move with them.

**Commit:** 2: stencilsource: take StencilSource and StencilBaseByStamp out of fabric
