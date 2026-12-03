Fixed: the wrapped comment at `internal/gatecli/doc.go:509`, which broke mid-sentence at a comma.
It is now two sentences, one per line, in a commit with the subject `fix: break the doc.go farm-local line comment at sentence boundaries`.

`lym gate test --gate darn-write` then passed: tier1 ran 1114 tests with 1113 passed and 1 skipped, and the tier0 guard ran 177 with all passed.

Left: nothing.
