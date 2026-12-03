# Cap production file length with a ratchet and split the longest files

`production-file-size-cap` · Task · enhancement, pattern · running · Code-Burler-Review

## Seen (2026-12-03)

41 production Go files under `internal/` and `cmd/` pass 1000 lines (`git ls-files` with `wc -l`).
The largest: `internal/fabricengine/destroy.go` (3149), `internal/shedadapters/bouncer.go` (2412), `internal/loomcli/decision.go` (2374),
`internal/shuttleengine/wait.go` (2216), `internal/shuttleengine/run.go` (2014).
The operator does not want long files: an agent reads a file whole, and a long one costs every run that touches it.

## Work

A pattern check caps a production Go file's lines at 1000, with a ratchet:
the files over the cap today are listed with their current length and may only shrink,
and a new file, or one under the cap, may not pass it.
A file on the list that shrinks under the cap leaves the list.
This task adds the check alone and splits no file; splitting the long files is later work, one package per task.
