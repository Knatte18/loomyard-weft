# CardPackages lists a path written then removed within one gated card set

`planparser-exten-followup-8869ec` · Task · enhancement, loom · draft

Depends on: [`raddle-approval-twice-to-orch`](design-raddle-approval-twice-to-orch.md), [`planparser-extensionless-targets`](design-planparser-extensionless-targets.md), [`gates-skip-guards-and-new-tests`](design-gates-skip-guards-and-new-tests.md), [`weave-batch-skew-misclassed`](design-weave-batch-skew-misclassed.md)

In internal/planparser/targetdirs.go, CardPackages keeps a target that one card in the gated set writes (writtenTo) and a later card in the same set deletes or moves away (removedFrom). The path is gone at gate time, so it cannot be remapped or recognised from disk, and ./<path> still reaches go test. An example is cards [edit("x/record#"), deleted("x/record#")] gated together. This applies to an extensionless file and to a removed Go directory alike. One possible rule is to drop an entry whose directory is missing from disk and that a later card's cover or Move source names, whatever writtenTo says. Before building it, check whether a --card gate can run before every named card has run. The run planparser-extensionless-targets accepted this gap as outside its goal (review finding F2, round 1).

The arbiter of run planparser-extensionless-targets left this work outside the run when it ruled finding F2 of round 1 at Code-Bouncer: Accept the gap: a file that an earlier card in a gated set writes and a later card removes is still listed for go test. This predates the diff and is outside the goal of counting an on-disk extensionless file target for its parent directory, so this run builds no rule for it.
