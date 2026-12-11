# Fix five board faults: slug escape, render, replay, server write, exit

Fixes five faults that the fabric bug-hunt study (`docs/research/bug-hunt-fabric.md`) filed against `internal/boardengine` and `internal/boardserve`.
The study's preamble outcome and its index entry in `docs/research/README.md` now name the five as fixed, with the gap noted under design decisions.

## What changes

**Note slugs can no longer reach files outside the board directory.**
`ValidateEntrySlug` gains a file-name rule, `validateSlugIsFileName`, that refuses any slug holding `/`, `\` or `..`, whatever the entry's kind.
Before, only task and project slugs met the pair slug grammar, so a note slug such as `a/../../README` was stored,
and removing that note made `followDecisionRecords` delete `README.md` in the directory above the board.
The rule also runs on `Store.Rename` targets, on an `ApplyPatch` that changes the slug, and on entries the commit replay adds.
`followDecisionRecords` now skips, with a warning, any slug whose decision record name is no plain file name,
so a board stored before the rule never moves or removes a file outside its directory.

**A write the board cannot render is refused before its save.**
`boardCriticalSectionRollingBack` runs the new `checkRenders` before `store.Save()`.
It renders in memory and runs `fsx.PathGuard` on every output path, and refuses the write with "nothing was saved" on either failure.
Before, such a write saved `board.json` and moved or removed decision records, then reported failure at the render, and a retry met "already exists" or "not found".

**The commit replay runs the project removal rule and leaves no dangling references.**
In `internal/boardengine/replay.go`, a replayed removal, or a change that takes a project to another kind, is refused while an open entry names the project.
Such removals and kind changes now apply after the other entry changes, through `settle`,
which retries a refused one for as long as another lands, so a commit that removes a project together with its members lands whatever its entry order.
Once all removals settle, `dropRemovedReferences` strips the removed slugs from every remaining entry's `ahead_of` and `order`.
`changeEntry` and `removeEntry` now return their refusal instead of recording it.
`settle` decides when a removal's or project kind change's refusal is final, and `Apply` records any other change's refusal at once.

**The board server answers 200 for a write that landed.**
`applyWrite` returns a nil entry and a warning, not an error, when the board cannot be read back after the write or lists the entry apart from its entries, as it does a project.
`serveWrite` answers those with `{"ok":true,"warning":…}` instead of 422, and `board.html` applies an entry only when the answer carries one.

**`boardserve.Run` keeps its lock until its requests end, and its exit wait is bounded.**
`Run` now drains and calls `Shutdown` before it releases the server lock, so a failed lock release no longer skips the drain.
`Shutdown` waits at most the new `Options.ShutdownBound`, then `Close` drops the connections still open.
The `http.Server` gains `ReadTimeout: Options.ReadBound`, so a client that stalls while it sends a body holds no connection open for good.
`Run` applies no default for either field: a zero `ShutdownBound` ends the wait at once, and a zero `ReadBound` sets no read timeout.
`serveOptions` in `internal/boardcli/serveopen.go` passes the new constants `DefaultShutdownBound` (30 s) and `DefaultReadBound` (1 min, kept above `DefaultPollBound`).
A lock release error and a serve error are joined into `Run`'s return.
The `lym board serve` help states the bounded wait.

## Design decisions

- The file-name rule refuses any `..` substring, not only a `..` path segment, so `a..b` is refused too.
  This is the plain no-`..` rule; the full pair slug grammar still applies only to task and project slugs.
- An entry stored under an escaping slug before this change stays renamable and removable.
  While it renders a file outside the board directory, which a slug with a `..` path segment and a body or project overview does, every other write is refused before its save,
  with an error naming the way forward: rename or remove that entry.
- `checkRenders` checks the in-memory render and its paths only.
  A file write that fails after the save, such as a full disk in `RenderToDisk`, still returns an error although `board.json` changed.
  Reporting that case as saved with a warning stays open.
- The replay runs the kind, label and dependency checks, the run lock, the slug file-name rule on adds, and the project removal rule.
  The promotion, park, task-creation and raddle store rules stay a direct write's alone, since some of them judge the writing session, which a replay of another machine's commit cannot.
  The replay header and `internal/boardengine/doc.go` now say so instead of claiming every write check.
- After `ShutdownBound`, `http.Server.Close` does not wait for handlers.
  A handler still running then, such as one waiting on the board's write lock, may outlive the lock release; the board's own write lock still serializes it against a new server's writes.
  The `Run` doc and the package lifecycle doc say so.

## To check by hand

- `internal/boardengine/replay.go`, `changeEntry`: a replayed change of a project's kind now meets the project removal rule, and such changes apply after the other entry changes.
  Confirm that a commit that changes the project's kind and moves its members out lands, and that one leaving an open member refuses.
- `internal/boardengine/doc.go` and the `replay.go` header: the replay runs a narrower set of write rules than a direct write.
  Confirm that skipping the promotion, park, task-creation and raddle store rules on replay is acceptable.
- `internal/boardengine/board.go`, the `RenderToDisk` call after `store.Save()`: a file write failing there still reports a saved write as failed.
- `docs/research/bug-hunt-fabric.md` and `docs/research/README.md`: confirm the outcome text agrees with what this change fixes and with the gap above.

## Merge danger

**Door:** two-way
**Blast radius:** board
