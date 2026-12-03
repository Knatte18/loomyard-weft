Fixed all three comment findings, committed as `fix: rewrap comments about the late driver to sentence and line-length rules`.
Only comments changed.

- `internal/battencli/wire.go:527` (line length): split into shorter sentences.
- `internal/battenshed/deps.go:176` (wrapped break): rewritten as two sentences, one per line.
- `internal/battenshed/innerrun_test.go:707` (wrapped break): rewritten as separate sentences, one per line.

`lym gate test --gate darn-write` passed with 0 failures in tier1 and the tier0 guard.
No failure is left open.
