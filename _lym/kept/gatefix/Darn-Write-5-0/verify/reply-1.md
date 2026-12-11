Fixed `internal/loomrecipe.TestTapestryBlocks/rows`, commit 8c6fafc41.

The testdata `tapestry-rows-before-motif.yaml` still ended at the removed Friction-Reflect row.
It now ends at Finalize, with Finalize's `on_done` empty and `terminals: [Finalize]`.
It also drops the Friction-Reflect comments.
No test or assertion changed.

`lym gate test --gate darn-write ./internal/loomrecipe` passes (307 passed).
I did not run the whole-repo gate.
