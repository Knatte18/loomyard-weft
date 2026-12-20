```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I checked each function and branch the diff adds or changes against a concrete input.

**List: each function or branch, the case run, correct or not**

- **`requireRenderAtPrime` (`seam_integration_test.go:78-106`), `EventFor` fails:** `t.Fatalf`, and nothing is left half-done. Correct.
- **`requireRenderAtPrime`, `Render` errors:** `t.Fatalf`. Correct.
- **`requireRenderAtPrime`, `Written` differs from `renderedFiles` or there is a warning:** `t.Errorf` reports the whole report. Correct.
- **`requireRenderAtPrime`, called with the unanchored `TestSeam_PullTakeIn` hub after its pull and Bolt pull:**
  - The files the pull rendered are still on disk.
  - `Written` comes only from this render. `Render` appends to `Written` only when it writes a file, an absent file or one carrying heddle's marker (`render.go:157-161`).
  - So the state left by earlier steps can satisfy the stat checks but not the `Written` check.
  - The root check is skipped at anchor ".", as the deleted NoAnchor row also skipped it.
  - Correct, and it cannot pass vacuously.
- **`requireRenderAtPrime`, anchor `backend`:** the file must exist under the anchor path and be absent at the worktree root. That holds both ways round. Correct.
- **`TestAnchoredHub_RenderAndClone`, first step fails:** `t.Run` returns false and the flow returns before the clone. Correct.
- **`TestAnchoredHub_RenderAndClone`, the `heddle.json` that step 1 saves:** it sits uncommitted in the source board, so the clone of the bares never sees it. The clone renders from the shipped layer only, as the old `NewHub(".")` test did. Correct.
- **`TestAnchoredHub_RenderAndClone`, the clone path built from `envelope.Anchor`:**
  - `runCloneWithReset` always emits `"anchor"` (`fabriccli/clone.go:262`).
  - `readAnchor` takes the anchor from the marker on the records branch, falling back to the clone's `--subpath`, which this call leaves empty (`fabricengine/cloneflow.go:267-286`).
  - The old path, built from `hub.Anchor`, failed on the farm. So the clone resolves an anchor other than `backend`, most likely ".", because the source's anchor marker is not on the remote branch the clone reads.
  - `filepath.Join` with "." or "" gives the worktree root. With any recorded anchor it gives that anchor. Either way the path is where the seam's `Made` event renders (`EventFor` takes `Anchor` from `l.AnchorPath()`).
  - The file must exist and open with `heddleengine.Marker`, so the check cannot pass vacuously.
  - Correct. The fixed path has still not run, as the change description admits.
- **`TestAnchoredHub_RenderAndClone`, JSON unmarshal fails:** `t.Fatalf` runs before `RegisterTeardown`. That matches the old test. Correct.
- **`TestSeam_PullTakeIn`, the plain clone of `hub.CodeBare` standing in for another machine:**
  - It clones on the prime's current branch, commits `AGENTS.md`, then pushes `origin HEAD` to that same branch. The old `CloneSecond` prime push did the same.
  - The pull's take-in is the same commit.
  - Correct.
- **`TestSeam_PullTakeIn`, `pushHeddleFile(t, hub, …)` in place of `second`:**
  - `CloneSecond` shared `h.RecordsBare` and the board branch name.
  - The helper already works from a clone of its own.
  - So it pushes the same ref with the same content, and the Bolt-pull-renders-nothing check is unchanged.
  - Correct.
- **`TestBoltReplayOfHeddleEntries` setup, base store committed and pushed:** this is the old `sharedBase`, inline. Correct.
- **Step 1, a check fails through `t.Errorf`:** the trailing push still runs, the subtest reports failure and the flow returns. Correct.
- **Step 1, `pullBolt` fails through `t.Fatalf`:** the push is skipped and the flow returns, so the second step never starts from a diverged board. Correct.
- **Step 1, the closing push:**
  - After the replay, HEAD is the replayed local commit on top of upstream, and the push fast-forwards.
  - Both sides then hold x="X local" and y="Y origin".
  - Correct.
- **Step 2, its two commits:**
  - Local sets x="X local again" and leaves y="Y origin".
  - Origin, cloned from the just-pushed tip, sets x="X origin".
  - That is a text conflict on entry x, the same conflict the old test made.
  - Correct.
- **Step 2, the expected set-aside tag:** step 1 asserted that no set-aside tag exists. So the tag list holds only `set-aside/replayer/heddle/`+`local[:12]` of step 2's commit, and exact equality still holds. Correct.
- **Step 2, HEAD equals upstream and origin's overview exists:**
  - The overview also existed after step 1, because step 1's origin commit renders it.
  - So the stat alone could now be satisfied by step 1's state.
  - The preceding HEAD-equals-upstream check pins the tree to upstream, which holds the overview. No outcome check is lost.
  - Correct.

**Findings:** none. Every changed branch I ran gives the right result and fails without leaving state inconsistent.

**Tool calls**
1. `internal/hubforge/reanchor.go:40-75` and a grep of anchor handling in `internal/fabriccore/cloneflow.go`. My context lacked where an anchor marker gets committed and how the clone's verdict picks its anchor, which settles what `envelope.Anchor` resolves to.

No throwaway repository was created.
