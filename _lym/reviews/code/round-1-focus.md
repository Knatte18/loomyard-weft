---
round: 1
focus:
  - "Coverage of the record's 'every row whose agent writes an output file follows the same rule': list the stencils that name an output path (loom, harden, autonomy, seat, burler, gatefix, darn and others) and the roles spawned from them. Does each role receive the edit directive's `### Output files` section, and does any stencil text around its output path contradict that rule or steer the agent to use the path as written?"
  - "Handoff and note stencils: find every stencil an agent follows to write its own handoff, note or context summary, not only `contracts/stencils/orch/orch-template-note.md`. Does each keep output paths out and name the verb, as the record and `pattern/PATTERN-stencil-ownership.md` say?"
  - "Which run `ReadRunOutputs` (`internal/shuttleengine/runoutputs.go`) answers with: trace the real writers of `StrandName`, `Outcome`, `Step` and `CreatedAt` through start, resume, re-spawn, context cycle and finished runs. Can a caller get another run's or an earlier row's files? Check a reused strand name, an agent whose run no shed step started, forks and subagents, and the fallback to the newest tied step."
  - "Are the files an agent is told to write all in the record's `OutputFiles`? Check the claim in both edit directives that an unlisted file has its path in `prompt_path` or an instruction file it names, and the darn stop-report path. Does the refusal or fallback wording hold for every spawned role, including roles that stand outside the run's worktree?"
  - "The verb's wiring in `internal/loomcli/cli.go` and `outputpaths.go`, and `lymcwd.ResolveInside`: config load and reconcile from a directory above or beside the anchor or in the records sibling, a cwd under the anchor's link, and whether help, audience annotation, docs and PATTERN text state what the code does."
  - "Tests: does the renamed `internal/loomcli/wiringfamily_backendhub_test.go` still check all the drift steps it did, and do its new cases and the `govalues_test.go` rows test what their comments claim, including the choice between runs of different steps or ages?"
---

Seed for round 1. The diff adds one verb, a record reader, a cwd resolver and short stencil text. The main questions are whether the stencil side reaches every role the record names, and whether the record-selection rule returns the caller's own files.
