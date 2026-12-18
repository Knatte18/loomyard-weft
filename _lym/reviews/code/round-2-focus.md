---
round: 2
focus:
  - "Extensionless file targets across every consumer of `CardTargetDirs` in `internal/planparser/targetdirs.go`: does each of `CardPackages`, `createdDirs` in `internal/planparser/verifypackage.go`, `cardFootprint` in `internal/batcher/dag.go` and the estimate in `internal/batcher/estimate.go` (which passes the directory to `diskSizes.TestFiles` and so to `os.ReadDir`) count an existing extensionless file for its parent directory, including for a card that edits such a file? Check also that each caller has the worktree root it needs, and what it gets when that root is empty."
  - "An extensionless file that one card writes as a self glyph and a later card in the same gated set deletes or renames away is absent from disk at gate time: does `CardPackages` in `internal/planparser/targetdirs.go` still list `./<file>` for `go test`, can a `--card` gate run in that state, and does the diff or the change description settle whether that is accepted?"
---

Both entries name open questions from this round.
