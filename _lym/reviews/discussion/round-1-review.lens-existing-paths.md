```yaml
lens: existing-paths
outcome: reported
```

Lens: existing-paths. I traced the code paths that already run against the state each decision changes: who writes the code store's objects, refs and logs, who runs the `lym fabric` writer verbs, and where tented sessions run git.

**Paths traced, per decision**

- D10, a merge task's darn writer running `lym fabric merge-in`, `merge-stage`, `merge --continue` and `merge --abort` in its tented worktree: **breaks**.
- D10 with D4, D6 and D7, a merge-in concluded by raw git instead (`git merge` refused, `git commit` refused mid-merge, a host commit with one parent): **breaks**, no route is left.
- D4 and D10, the LLM driver's repairs (the stranded-branch `git -C <repo> branch -D`, and the `lym fabric remove`, `prune`, `cleanup`, `reconcile` and `merge-in` repairs): **breaks**.
- D8 and D10, lym's own object writes through a throwaway index (`gitrepo.Repo.WorktreeTree`, wrapped by `Fabric.WorktreeTreeID`): **breaks** for any caller inside a tent; I could not confirm the callers.
- D10, Webster Master's `lym webster reset --to report-head` and its bracket verbs run from Master's shell: **unconfirmed**; the record is silent on them.
- D4 and D7, the arbiter fix running only `git add` and `git commit` on the branch it found: **survives** (brokered, own branch, no merge in progress).
- D10, Finalize and Parent-Align reached through a tented `lym loom step --until-stop`: **survives**. The `loom-step` gated kind runs them on the host (`internal/loomcli/doc.go:288-292`), and `internal/mergeresolve`'s Go staging and commit run there too.
- D8, the detached pusher: **survives**. `SpawnDetachedPush` already forks nothing inside a tent (`internal/fabricengine/spawn.go:37`), and brokered commits are made on the host.
- D8, records commits through `_lym` and in-tent `lym board` and `loom decision`: **survives**. They write Bolt's common dir, whose grants stay.
- D2, `gitexec`'s in-tent freeze skip (`internal/gitexec/freeze.go:91`): **survives**. It depends on the tent mark, not on PATH.
- D9, `tentGuards`: **survives**. It already probes the worktree's program paths and is shared by launch, revival and code-run confinement (`internal/shuttleengine/tenterreach.go:54-114`), so adding the store and shim-dir probes fits that seam.

**Findings**

1. **BLOCKING, design.** Location: `_lym/discussion/decision-record.md` D10 (also D4, D6).
   - Summary: D10 refuses every code-store-writing `lym fabric` verb inside a tent, which breaks beam merge tasks, and the record never mentions them.
   - The tented darn writer is told to run `lym fabric merge-in`, `merge-stage` and `merge --continue`, and fabric explicitly allows those four verbs for it.
   - The raw-git fallback is closed as well: D4 refuses `merge`, D6 refuses a commit while a merge is in progress, and D7 would make a one-parent commit that drops the merge.
   - So no tented route concludes a merge, and `lym beam merge-parent` tasks cannot run with tenting on.
   - Evidence: `internal/fabriccli/doc.go` (Merge section, "A merge task's darn writer may run these verbs in its own worktree: `merge-in`, `merge-stage`, `merge --continue` and `merge --abort`"); `internal/beamcli/mergeparent.go` `mergeParentBody` (the "Run `lym fabric merge-in`…" bullet).

2. **MEDIUM, design.** Location: decision-record D4 and D10.
   - Summary: the tented LLM driver's documented repairs are refused, and the record does not say so.
   - Its one raw-git mutation, `git -C <repo> branch -D <branch>`, hits D4's refused `branch` write forms.
   - Its repairs through `lym fabric remove`, `prune`, `cleanup --apply`, `reconcile` and a mid-run `merge-in` hit D10's refusal.
   - The driver runs as a strand that the host runner starts under the `loom-driver` kind, so it is confined like every shuttle LLM session.
   - Evidence: `contracts/stencils/shed/shed-template-driver-guide.md:20-46`; `internal/loomcli/doc.go:288-292`.

3. **MEDIUM, design.** Location: decision-record D10 (claim) against D8.
   - Summary: D10 asserts that gate, card verify and the farm path write nothing in the code store, but lym's own "read-only" tree-id read writes objects there.
   - `gitrepo.Repo.WorktreeTree` runs `read-tree HEAD`, `add -A` and `write-tree` against a temporary index. That writes blobs and trees into the common dir's `objects`.
   - `Fabric.WorktreeTreeID` wraps it and its doc calls it a read-only tree-id read.
   - Any in-tent caller fails once D8 drops `objects` write.
   - The record has no evidence for its "write nothing there" claim. I could not confirm which verbs call `WorktreeTreeID` (my grep looked for the wrong name).
   - Evidence: `internal/gitrepo/treereads.go:482-503`; `internal/fabricengine/worktreetree.go:1-4`.

4. **MEDIUM, design.** Location: decision-record D10.
   - Summary: D10's list of in-tent verbs leaves out Webster Master's bracket verbs, including `lym webster reset --to report-head`, which moves the task branch.
   - D10 places code-store writers "on the host through the broker's gated kinds". But Master runs these verbs from its own shell, which I take to be tented (not confirmed). If so, after D8 the reset fails partway on a permission error, with no refusal and no broker route, and the record does not address it.
   - Evidence: `contracts/stencils/webster/webster-template-master.md:198-200`; `internal/webstercli/reset.go:152` ("moved the remote task branch but not the checkout"); `internal/webstercli/fixverify.go:35` (webster verbs do run inside a tent).

I created no throwaway repository.

**Tool calls**

1. grep of object-writing git calls in gitrepo and the gate packages: to learn whether lym's own paths write the code store's objects.
2. `webstercli/wiring.go`, `fixverify.go` and the `reset.go` tent grep: to learn whether webster verbs run inside a tent.
3. grep of stencils for `lym fabric`/`lym webster` verbs: refused by a hook (the pattern held a `lym webster` string), so nothing was read.
4. `gitrepo/treereads.go` `WorktreeTree` and `indexbuild.go`: to confirm what the throwaway-index tree build writes.
5. grep of callers of the object-writing gitrepo methods: to find which fabric paths use them.
6. `fabricengine/worktreetree.go` header and callers grep: to identify the `WorktreeTreeID` wrapper; its callers stayed unresolved.
