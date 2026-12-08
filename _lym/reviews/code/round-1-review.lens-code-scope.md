```yaml
lens: code-scope
outcome: reported
```

Lens: code-scope. I traced each change in the diff to the board entry's goal points.

**Decisions** (the decision record alone; `## Goal` holds three goal points and there are no `Added after Discussion` entries):
- **G1, profile the dobby while runs are in flight.** No code change builds it. The change description reports `/proc/&lt;pid&gt;/stat` and `/proc/&lt;pid&gt;/io` sampling, which is neither a CPU profile nor sampled stacks. See finding F2.
- **G2, make the dobby event-driven** (wake on file events, creel mail or a pass exit; keep a timer only for deadlines). No change builds it. See finding F1.
- **G3, a tick with nothing changed does no work.** Change C1 builds it only in part: an unchanged tick costs less, but it still does the full probe work. See finding F1.

**Changes:**
- **C1, one go-git object store per common git directory, shared by every handle in the process** (`gogit.go`: `objectStore`, `objectStores`, `sharedObjectStore`, `checkoutStorage`, the open path; `gitrepo.go`: the `Repo` fields). This traces to the problem the board entry reports, the dobby's CPU per tick, and builds G3 in part.
- **C2, the pack-set sync before each read** (`syncPacks`, the `readGoGit` rewrite, `packDir`, the `packFingerprint` signature). Forced by C1: an index kept for the life of the process goes stale after a fetch, repack or gc.
- **C3, the `worktree.go` type-assertion rename.** Forced by C1.
- **C4, the test changes** (the `objectStoreOf` helper, the reindex-count reads, the deleted-pack step, `HandlesShareOneObjectStore`). Forced by C1 and C2.
- **C5, `doc.go` and the `PATTERN-gitrepo-client-boundary` background.** Forced by C1 and C2, which made the old text stale.

Every change traces to a goal point or is forced by one that does, so there is no unrequested scope.

**Findings:**

- **F1. MEDIUM, scope.** Location: `internal/gitrepo/gogit.go` (the whole change); the gap is in `internal/dobbyengine/loop.go`.
  - Summary: the board entry's goals G2 and G3 are not built. The probe tick still runs every probe tick, at batten's `notice_probe_s`, with the same steps, whether or not anything changed; the diff only makes each object read cheaper.
  - Evidence:
    - `_lym/discussion/decision-record.md:17-19` asks for wakes on change, a timer kept only for deadlines, and no work on an unchanged tick.
    - `internal/dobbyengine/loop.go:733` sets `probeDue` on time alone.
    - `internal/dobbyengine/loop.go:784-786` floors the wait at `d.probe` whether or not the watch fired.
    - `_lym/landing/summary.md` ("Design decisions") declines the restructure on the writer's own judgment. That decision is not recorded by the parent.
  - Fix: either build G2/G3, or have the parent rule that the measured fix replaces them. This is a call outside the fixer's write surface, so defer it to the parent.

- **F2. LOW, scope.**
  - Summary: G1 asks for a CPU profile or sampled stacks to find what each tick costs. The run took per-process CPU and I/O counters, then inferred pack-index decoding from read sizes (~27 MB matched against 24 MB of `.idx` files). No stack or profile shows that the time is spent in go-git's index decode.
  - Evidence: `_lym/landing/summary.md` "What was measured"; `_lym/discussion/decision-record.md:16`.
  - Fix: take a CPU profile or sampled stacks of the dobby on this branch and the base, and state the attributed frames in the change description. Otherwise the parent accepts the inference.

I made no tool calls and created no throwaway repositories.
