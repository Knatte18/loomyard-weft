```yaml
lens: existing-paths
outcome: reported
```

Lens: existing-paths. I traced the existing code paths that write or read the state each decision changes.

**Paths traced, per decision**

- D1, Claude env file `command.go:331`: it prepends the `LYM_BIN` dir after the rc reorders PATH. The shim survives only if the record's "keeps the shim directory ahead" is built into that same file. The record says so, so this **survives**.
- D1/D9, `tentGuards`: `tenterreach.go:82` already adds `userStateDir` to the paths a session must not write, and the shim dir lies under it. D9's added probe overlaps the existing check without conflict. **Survives.**
- D2, gitexec spawns: `exec.Command("git")` appears in `gitexec.go:218`, `repoconfig.go:205`, `hostgate.go:103` and `freeze.go:92/96`. All are inside the package D2 resolves around. **Survives.**
- D3, `LYM_*` handoff: the shipped policy's `env.keep` carries `LYM_*` (`grants.yaml`, env section). **Survives.**
- D6 floor vs the in-tent push path: `spawn.go:37` does no detached push inside a tent, so the host pusher raises the origin tracking ref later. The floor stays conservative. **Survives.**
- D6/D7 vs the arbiter fix session: it is brokered to a host runner in the task worktree (`loomcli/arbiter.go:235-250`) and commits only with `git add` and `git commit` on its branch (`loom-fragment-arbiter-fix.md:15`). **Survives.**
- D6/D7 vs Parent-Align: `mergeresolve` concludes through the host driver's `Fabric.MergeStage*`/`MergeContinue` (`mergeresolve.go:135-141`). The tented session only edits files. **Survives.**
- D7/D8 vs the webster implementer: it never resets, amends or rebases (`webster-body-implementer.md:103`). **Survives.**
- D8 vs the gate, card verify and the farm: they only read (`verify.go:358,697,720`; `farmattempt.go:149` `TreePack`). **Survives.**
- D8/D10 vs webster Master's `lym webster reset --to report-head`: **breaks** (finding 1).
- D10 vs the merge task's darn writer running `lym fabric merge-in`, `merge-stage` and `merge --continue`/`--abort`: **breaks** (finding 2).
- D6/D7 vs a commit concluding a merge in a tented worktree: **breaks** (folded into finding 2).
- D1 vs `lym claude run` sessions: already stated as out of scope. **Survives as stated.**

**Findings**

1. **BLOCKING, design, decision-record.md D10.**
   - **Summary:** D10 claims no in-tent lym verb writes the code store. But tented webster Master runs `lym webster reset --to report-head` inside its own run, and that resets the code store in-process. After D8 it fails midway on a permission error, and the record neither refuses it at the tent mark nor routes it through the broker.
   - **Evidence:**
     - `webster-template-master.md:197-199` has Master run `lym webster reset --to report-head`.
     - `webstercli/doc.go` (Reset section): report-head is the one reset "Master runs inside its run".
     - `webstercli/reset.go:150` calls `fab.ResetPairCode`, with no tent check in `reset.go`.
     - `fabricengine/destroy.go:2869` runs `resetHardTo(…f.code…)`, which writes the code store's refs and logs.
   - **Note:** D10's list of in-tent verbs, and the support log's "only `lym fabric` write verbs", rest on no recorded search.

2. **BLOCKING, design, decision-record.md D10, with D6 and D7.**
   - **Summary:** The merge task's darn writer is told to run `lym fabric merge-in <parent>`, `merge-stage` and `merge --continue` in its worktree. The sandboxed-role guard admits exactly those verbs for that writer. D10 refuses every `lym fabric` code-store write in a tent, so every merge task filed by `lym beam merge-parent` stops under tenting. The writer's fallback also fails:
     - D4 refuses `git merge`.
     - D6 refuses a commit while a merge is in progress.
     - D7 would turn a concluding commit into a one-parent commit, dropping the merge.
   - **Gap:** The record says nothing about this flow. It neither routes the merge verbs through a host kind nor states the loss as a bound.
   - **Evidence:**
     - `beamcli/mergeparent.go:154-155`.
     - `fabriccli/doc.go` (Merge section): "A merge task's darn writer may run these verbs in its own worktree".
     - `fabriccli/roleguard.go:302-306,373`.
     - decision-record.md D6 line 128 and D7 line 148.

**Tool calls**

1. Read `fabricengine/spawn.go:30-45`, `fabriccli/fabric.go:540-555`, the loom tent branches, and the owner-archive callers. The manifest lacked the in-tent push and loom paths, which bear on D6's floor and D10.
2. Read `fabricengine/destroy.go` `ResetPairCode` and the roleguard merge-writer lines. The manifest had only a grep line for each, and I needed what the reset writes and whether merge verbs are admitted.
3. Read `loomcli/arbiter.go:225-250`. The manifest did not show where the arbiter's committing session runs.
4. Grepped stencils and specs for `lym fabric` write verbs. This checked which tented roles are told to run them, for D10.

I created no throwaway repositories.
