No findings.

Task: rerun each finding's own search for sites the fix missed (F1: the stays-local sentence; F2: the "empty reads beam.gate_host" claim).

- F1: no other site repeats "names the rule that keeps each tier run" or "keeps each tier run on this machine". The only match for the claim is the rewritten `doc.go:520`, and `doc.go:521` is unchanged, as the review asked.
- F2: `cli.go:224` is now the only comment that says an empty `--host` reads `beam.gate_host`. The `doc.go:521` sibling already carries the same guard (hub worktree, farm on). The other "empty reads" matches are unrelated fields.

No throwaway repositories were created.

Tool calls:
1. `grep` for the F1 and F2 phrases across Go and markdown, excluding `_lym`, `.lym` and `.scratch`: my context held only the two edited sites, not the rest of the tree.
2. `grep` for `gate_host` near empty/unset wording in `internal` and `docs`: to catch sibling wordings the first search's phrases would miss.
