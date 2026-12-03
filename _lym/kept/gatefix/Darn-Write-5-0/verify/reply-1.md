Fixed every failure in the report, in commit a763af843 (comment text only):

- `internal/beamcli/doc.go:216` (wrapped break, line length): split into shorter sentences.
- `internal/hubgeom/doc.go:87` (wrapped break): rewritten as one sentence per line.
- `internal/shuttleengine/claudeengine/accountverbs.go:262` (wrapped break): rewritten as one sentence per line.
- `internal/shuttleengine/claudeengine/doc.go:172` (line length): split into two sentences.

`lym gate test --gate darn-write` exited 0 with no failures. Nothing left unfixed.
