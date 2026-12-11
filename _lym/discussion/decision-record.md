## Goal

```markdown
Five board bugs, each found in review of the code, each with a one-line fix.
The first opens a path escape through note slugs; the second is the render failure that escape reaches on demand.

## A note slug with / or .. reaches files outside the board directory

A note's slug is never checked for `/`, `\` or `..`, and the board joins slugs into file paths with no guard, so a note slug can reach files outside the board directory.

- `ValidateEntrySlug` (`internal/boardengine/task.go:524`) checks only the length limit and the root reservation.
  The pair slug grammar runs only for task and project slugs (`checkNewSlugs`, `internal/boardengine/slugrule.go:29-31` skips every other kind),
  and `Store.Rename` (`internal/boardengine/rename.go:73-78`) checks the same two rules alone.
- `followDecisionRecords` (`internal/boardengine/decision.go:161-167`) runs `os.Remove(filepath.Join(boardPath, DecisionFileName(slug)))` for every entry a write removes, discussed or not.
  For a note slug such as `a/../../README`, `filepath.Join` cleans the path to `README.md` in the directory above the board, and removing or pruning the note deletes that file.
  A rename to such a slug moves a decision record there through `os.Rename` (`decision.go:142-144`).
- `RenderToDisk` (`internal/boardengine/render.go:41-43`) guards its own paths with `fsx.PathGuard`, but only after `store.Save()` (`internal/boardengine/board.go:239`).
  A note whose slug holds a separator and that has a body is saved, and from then on every board write fails at the render.

Any session that may upsert a note reaches this.

Fix: apply the pair slug grammar, or at least a no-separator, no-`..` rule, to every kind's slug and to rename targets.

## A board write whose render fails reports failure after saving

A board write whose render fails is reported as failed although `board.json` and the decision-record files already changed.

- `boardCriticalSectionRollingBack` (`internal/boardengine/board.go:239-262`) saves the store, runs `followDecisionRecords` and then `RenderToDisk`.
  A render error is returned through `rolledBack`, which undoes nothing when the caller passed no rollback, and most callers pass none.
- The caller sees an error, but the entry is saved, and a removed entry's decision record is already deleted or a renamed entry's record already moved.
- A caller that retries the write is then refused: "already exists" for a create, "not found" for a remove.

Fix: render before the save, or report a saved write whose render failed as a success with a render warning.

## The board replay skips the write checks its doc promises

The board's commit replay does not run the write checks its doc promises, so a replayed removal can leave dangling project, order and `ahead_of` references on origin's board.

- The header of `internal/boardengine/replay.go:4-6` says each entry-level change "goes through the board's own write checks".
- `addEntry` (`replay.go:679-698`) runs only `normalizeTask` and `validateWrite`.
  `removeEntry` (`replay.go:780-799`) refuses only a `depends_on` that names the removed slug and a run lock.
  Neither runs the slug, park, project or discussed-promotion rules that a direct board write runs before its save (`internal/boardengine/board.go:225-236`).
- A replayed removal of a project, or of a member listed in another entry's `order` or `ahead_of`, is applied onto origin's board with those references left standing.
  A direct removal strips or refuses them.
- The replay is the path every other machine's board commits take, so the dangling state reaches every clone.

Fix: run the store's own removal rule, and the write rules the doc names, on each replayed change.

## The board server answers 422 for a write that landed

The board web server answers 422 for a write that already landed when its re-read of the board fails.

- `applyWrite` (`internal/boardserve/write.go:125-150`) runs the upsert, promote or status write and then re-reads the board with `Board.View()` to return the entry.
  If that read fails, or the entry is not in the view, it returns a plain error.
- `serveWrite` (`internal/boardserve/server.go:326-335`) answers any error that is not a stale-revision conflict with 422 Unprocessable Entity.
- The page shows the operator a refused write that is already on the board.
  Re-sending it with the old revision then meets a 409, or for a create a duplicate-slug refusal.

Fix: once the write returned nil, answer success, with the entry omitted or a warning when the re-read fails.

## boardserve.Run can return with requests in flight and waits unbounded

`boardserve.Run` can return while requests are still in flight, and its exit wait has no bound, contrary to its doc.

- `Run`'s doc (`internal/boardserve/run.go:102-105`) says "It returns only after the requests in flight finished".
- At exit, `Run` closes the listener and releases the server lock (`run.go:173-177`).
  When `serverLock.Release()` fails it returns at once, skipping `server.beginDrain()` and `httpServer.Shutdown`.
  In-flight board writes keep running in a process whose lock a new server may already hold.
- On the normal path `httpServer.Shutdown(context.Background())` (`run.go:180`) waits with no deadline.
  The `http.Server` sets only `ReadHeaderTimeout` (`run.go:160`), with no `ReadTimeout`, `WriteTimeout` or `IdleTimeout`.
  One authorized request that stalls while its body is read keeps `Run` from ever returning.

Fix: drain and shut down before releasing the lock, and give `Shutdown` and the server's reads a bound.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F1 (class design, severity BLOCKING, open in rounds 1)
  - F3 (class decision, severity MEDIUM, open in rounds 1)
  - F7 (class decision, severity LOW, open in rounds 1)
  - replay-kind-change-skips-project-removal-rule (class scope, severity MEDIUM, open in rounds 1)
  - replay-write-rules-narrowed-without-ruling (class decision, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-0e5a9d -->
- Ruled by arbiter on 2026-12-11, on finding F3, at round 1 at Code-Bouncer of run board-note-slug-path-escape: Keep the diff's narrowing: the replay runs the kind, label, dependency, run lock, slug file-name and project removal rules, and the promotion, park, task-creation and raddle store rules stay a direct write's alone, as the replay header and doc.go now say.
<!-- /lym:ruling arbiter-r1-0e5a9d -->

<!-- lym:ruling arbiter-r1-c3fbd1 -->
- Ruled by arbiter on 2026-12-11, on finding F7, at round 1 at Code-Bouncer of run board-note-slug-path-escape: Accept the gap: the diff takes the board entry's first fix option, checking the render before the save, so a file write that fails after the save still returns an error.
  Follow-up work outside the run, filed as the board note board-note-slug-followup-c3fbd1 (Report a board write whose post-save render file write fails as saved with a warning).
<!-- /lym:ruling arbiter-r1-c3fbd1 -->
