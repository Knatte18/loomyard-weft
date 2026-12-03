# Cap production file length with a ratchet and split the longest files

`production-file-size-cap` · Note · enhancement, pattern

## Seen (2026-12-03)

41 production Go files under `internal/` and `cmd/` pass 1000 lines (`git ls-files` with `wc -l`).
The largest: `internal/fabricengine/destroy.go` (3149), `internal/shedadapters/bouncer.go` (2412), `internal/loomcli/decision.go` (2374),
`internal/shuttleengine/wait.go` (2216), `internal/shuttleengine/run.go` (2014).
The operator does not want long files: an agent reads a file whole, and a long one costs every run that touches it.

## Idea

- A pattern check caps a production file's lines, with a ratchet: the files over the cap today are listed and may only shrink,
  and a new file or one under the cap may not pass it.
- Split the largest files along their own seams, one package per task, so parallel runs do not collide.
  `destroy.go` waits for the fabric-core chain, which is moving code into and out of it now.
