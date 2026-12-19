```yaml
lens: code-scope
outcome: reported
```

code-scope lens: trace each change in the diff to the board entry's goal points, and each goal point to the changes that build it.

**Changes and what each traces to:**
- **C1, switch the main flow's hub to the `backend` anchor** (`cleanup_integration_test.go:75`, doc comment at `:67-69`). Traces to Scope point 1, folding per-test hub builds into one flow, and Scope point 3, keeping every rule the deleted tests checked. The flow's existing scratch steps now check the scratch sweep at the anchor (`:128`, `:144`, `:336`, `:344`).
- **C2, the `pairAnchor` helper and its use in the refusal and beam calls** (`:180-183`, `:189`, `:198`). Forced by C1: `lymcwd.Resolve` refuses a cwd that is not exactly the anchored directory (`internal/lymcwd/lymcwd.go:95-97`). At a subpath hub that directory is no longer the pair worktree's root.
- **C3, prime calls changed from `run(h.PrimeWorktree(), ...)` to `run(anchor, ...)`** (`:213`, `:245`, `:265`, `:284`, `:308`, `:313`, `:322`, `:327`, `:353`, `:361`, `:399`, `:421`, `:435`). Forced by C1 for the same reason.
- **C4, deletion of `TestCleanupVerb_ScratchSegmentSweepsTheAnchorOfASubpathHub`** (diff piece, lines 162-200). Traces to Scope point 1: one hub shape now serves the whole package, so one hub template is built instead of two. Scope point 3 holds through C1: the link before the run, its unchanged raw target after `--apply`, and the removal of the aged child at the anchor all remain steps of the kept flow.

**Goal points and the changes that build them:**
- **Scope 1** (find per-test or per-subtest hub, pair, repo or worktree builds and fold them): C1 and C4. The package's other tests build no hub or repository:
  - `TestScratchSegment` uses only a temp directory per subtest.
  - `TestRunSegments` and `TestPrimeSegments` are in-memory.
  - `TestSweepUserTempRemovesATreeTheUserCannot` uses a temp directory and `unshare` and is not parallel.
  
  No other fold target remains.
- **Scope 2** (reuse one fixture across steps; a failed step ends its flow): already true of the kept flow, and C1 keeps it. No change needed.
- **Scope 3** (keep every rule the deleted tests checked): C1 together with C4.
- **Scope 4** (change no production code beyond what a shared fixture needs): kept. The diff touches only `cleanup_integration_test.go`.
- **Scope 5** (if a fold sheds little, say so and land only what clearly cuts cost): no diff hunk builds it. The change description carries it (`_lym/landing/summary.md:6`, `:25-27`).
- **Measure** (state processes, git calls and top-level tests before and after): no diff hunk builds it. The change description carries it (`summary.md:12-19`), and how well it does so is the handler's to judge.
- **`Added after Discussion` entries:** the record holds none (`_lym/discussion/decision-record.md`, all sections empty).

**Findings:** none. Every hunk traces to a goal point or is forced by C1, and no goal point that the diff could build is left unbuilt.

**Tool calls:** none made. My context already held the diff, the test file, the decision record, the board entry and the anchor rule in `lymcwd`.

**Throwaway repositories created:** none.
