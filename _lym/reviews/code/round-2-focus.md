---
round: 2
focus:
  - "`internal/shellguard/readonly.go` (`lymReadOnlyAllowed`) against `contracts/stencils/autonomy/autonomy-answerer.md` and `AnswererSpec` in `internal/autonomyengine/answerer.go`: can every role that renders the edit directive naming `lym loom output-paths` run that verb under its own guard and deny settings, and do the guard's comment and rows match what it allows?"
  - "`internal/loomcli/outputpaths.go` (`outputPathsCmd`) and `ReadRunOutputs` in `internal/shuttleengine/runoutputs.go`: does every refusal the verb can return name a way forward that works for its caller, and what does the caller get when its own run record cannot be read, when it has no strand name, and when an orch stands in a run's worktree?"
  - "`runOutputsOf` in `internal/shuttleengine/runoutputs.go`, `launch` in `internal/shuttleengine/run.go`, `internal/shuttleengine/relaunch.go` and `internal/shuttleengine/accountrelaunch.go`: does the `prompt_path` the verb returns name a file holding the start prompt after every kind of relaunch and for a run an older binary started, and do the verb's help, the `RunOutputs.PromptPath` comment and the tests agree with that?"
  - "`contracts/stencils/shed/shed-template-driver.md` (section `## Resume`), `resumeReportPath` and `driverResumeLine` in `internal/loomcli/driverresume.go`: after a resume, which stop-report path does the driver's text lead it to write?"
  - "`contracts/stencils/webster/webster-prefix-fork.md` and `internal/websterengine/runlevel.go`: what does an in-session webster implementer fork, running under Master's strand name, get from `lym loom output-paths`, and does its text lead it to its own batch report and away from Master's `outcome.yaml` and `summary.md`?"
  - "`contracts/orchrole/orch-role.md` (the bullet on `.scratch/handoff.md`) and the orch note template: does every text an agent follows to write its own handoff keep output paths out and name `lym loom output-paths`?"
---

The entries follow the places where the directive naming `lym loom output-paths` reaches an agent whose situation differs from a plain spawned one.
