```yaml
lens: board-scope
outcome: reported
```

Lens: board-scope. I checked the record's fit with the board entry, peer runs and parent commits.

**Findings**

1. **MEDIUM — D5 (reflection stencil), consistency.** Peer `tent-github-writes`, now landing at Finalize, rewrites `contracts/stencils/friction/friction-template-reflection.md`, the same stencil D5 rewords.
   - Its new wording: inside a tent, `lym selfreport create` refuses, so the agent files the issue as a board note with `lym board upsert` instead.
   - The report then records "the slug of each issue filed as a board note".
   - A failed `selfreport` call ends the turn only "for any reason but the tent refusal".
   - D5 never mentions this, and it says nothing on whether the agent the dobby now starts can run tented.
   - Evidence: `git -C …/tent-github-writes diff main...HEAD` on that stencil.
   - Fix: D5 builds on the landed tent wording and keeps it, and the provenance change replaces the `{{.task_slug}}` marker that this wording also uses.
   - D4's settle step must count a report that lists board-note slugs as a clean report.

2. **LOW — D6 (`lym reed detach`), design.** Peer `end-session-kills-shared-server` (at Describe) puts the hub's shared tmux server behind a server lock (`acquireServerLock`, `reed-server.lock`) across session end and boot, in `internal/reedengine/serverlock.go` and `overlay.go`.
   - The new detach verb acts on that same shared server.
   - It ends no session, so it conflicts with nothing, but D6 does not say whether it takes that lock.
   - Fix: state that detach needs no server lock (it ends no session or server), or take it.

3. **LOW — D3 versus the entry's "hub-level", scope.** The entry asks for a hub-level friction directory, so that "one friction seen in several runs is filed once".
   - D3 makes the directory machine-local, so the same friction seen on two machines of the hub is filed twice.
   - The rationale is sound (no cross-machine claim), but the Goal says "hub" and does not name this limit.
   - Fix: name the per-machine bound in D3 or Open risks.

**Entry goal points**
- `Friction-Reflect` leaves the loom recipes: met through the stub row (D1). The entry's own open point allows a stub.
- `Land` hands the notes to a hub-level directory, per slug, before teardown: met (D2, D3). The entry says "moves" and the record copies; teardown deletes the worktree copy, so the outcome is the same and the record says why.
- The dobby reflects batched like the board tidy, with one agent: met (D4). The scope is per machine (finding 3).
- Covered notes are deleted after the report, and later notes stay: met (D4).
- Open point on `Close-Window` / `Close-IDE`: decided (D6, D7).
- Open point on slot freeing versus window close: checked (D6 rationale, D7).
- Open point on in-flight runs resuming: met (D1).

**Entries, peers and parent commits checked**
- tent-github-writes: conflict on the stencil (finding 1).
- end-session-kills-shared-server: lock question only (finding 2).
- tented-token-renew-ahead: none. It touches `dobbyengine` loop and state files, a text-only overlap.
- tent-account-dir, gate-farm-first, language-format-lint, raddle-files-released, autonomy-levels-matrix, dag-batcher-run-followup-963d71: none.
- Parent commits: `lym loom peers` lists none.

**Decision notes**
- There is no `Decision for close-window-after-run-shed:` note on the board, and the record has no `Added after Discussion` entries.

**Tool calls**
- `lym loom peers`: the peer list and parent commits were not in my context.
- `ls` of the hub directory and a peer's `_lym`: to find where the peer records live.
- A grep of both peer records plus `git diff` of tent-github-writes' stencil: the peers' content touching the reflection stencil and reed was not in my context.
