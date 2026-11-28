```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency lens over the change set.

- **MEDIUM**. `_lym/landing/summary.md`, `## Tests`: it still says "The webstercli PersistentPreRunE test gains a row for a file that still sets `active`", but the F15 fix removed that row. Evidence: the "a batcher.yaml still setting the retired active key" row was deleted from `internal/webstercli/verbs_test.go` in d4a9e46f5, and the summary was edited this round without touching that line. The section also omits the new local-layer refusal row and the new wire-fault test, which matters less.
- **LOW**. `internal/loomcli/wiring.go`, the comment above `var preflightBatcher`: "so a broken batcher.yaml or a profile choice naming no profile fails the first row". The change set's own `TestWire_BatchProfileFaults` rows (`UnknownWebsterProfileRefusesWire`, `RetiredActiveKeyRefusesWireWithItsOwnWayForward`) pin that a webster profile fault or a retired key refuses `wire` before any row. Only a weaver profile fault, or a change after wiring, reaches the first row. The comment sits just above the block the fix rewrote.
- **LOW**. F8's rewording stopped at production files, and the test twins still describe one active batchifier:
  - `internal/websterengine/rebaseline_test.go:149`: "re-batched by the active batchifier"
  - `internal/websterengine/partition_test.go:92` and `:94`, plus the row names at `:118` and `:137`
  - `internal/websterengine/runlevel_test.go:1345` and `:1684`

Tool calls:
1. Grep for leftover "active batchifier/profile", "fix batcher.yaml" and "which named" wording: my context lacked the test files and docs outside the changed sites.
2. Grep for `weaver.yaml`, `batch_profile` and Preflight mentions outside the changed packages: my context lacked those siblings.
