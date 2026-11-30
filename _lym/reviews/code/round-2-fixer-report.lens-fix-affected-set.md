```yaml
lens: fix-affected-set
outcome: reported
```

Task: affected-set check of the F2 fix (the sites a `--resume-parked` pass must reach, and the callers of the changed loop argv).

Findings I left unchecked: none (F2 is the only fixed finding).

- LOW: the changed text is `battencli/arm.go`'s `spec.Loop.ChildFlags = []string{"--resume-parked"}`, which gives every step process `deps.ResumeParked`.
  - `battenshed/innerrun.go` still describes a per-process reset as if it were per pass. The field comment says "parkResumeSpent is whether a ResumeParked pass has reset the respawn count in this process already". The `Call` doc says "The dobby's resume pass of a parked run, deps.ResumeParked, resets the count once in the process. That pass therefore spawns whatever the count said."
  - Each row now runs in a step process of its own, so a pass that chains several Run-Shed steps resets `respawns` once in each step, not once in the pass. `parkResumeSpent` guards only repeated `Call`s inside one process.
  - Chained steps follow a `Stuck`, mostly a child state change, which restarts the count anyway. The effect on behaviour is therefore small, but the comment no longer says how often the cap is reset.

The rest of the set is covered:
- **Step-loop callers:** `RunUntilStop` has two in-process callers among the argv hits, `battencli/drive.go:221` (carries `ChildFlags`) and `loomcli/drivewiring.go:389` (`loom step`).
- **Child side:** `loom start` spawns `loom drive` (`drivewiring.go:474`) without the flag, and that is correct. In `loomcli`, `refuseByAct` is reached only through `refuseRestart`, whose grep hits are in `start.go` and `resume.go`. `loomPreStep` and `loomPreRun` do not call it in the text I read, so the child's drive and step do not refuse a parked run.
- **Other batten argv:** `battencli/cli.go:622` (`batten run <slug>`, the detached first pass) is not on the resume path.

Tool calls (2 of 6):
1. A grep of `loomcli` for the act-rule and `resume-parked` sites, a grep of non-test code for drive/step/run argvs, and a read of `ownercheck.go:150-180`. My context held only part of the child-side wiring.
2. A read of `start.go:535-560` and greps for the PreStep/PreRun hooks in `loomcli`, to see whether the child's drive or step consults the act rule. My context did not show those hooks. The log grep in the same call failed on ugrep's complexity limit and gave nothing.
