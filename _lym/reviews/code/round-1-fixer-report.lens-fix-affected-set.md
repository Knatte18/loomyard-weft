Fix-affected-set report (F1 and F2 checked; none left unchecked):

**LOW** — `smoke_prebootstrap_integration_test.go:309`, the `llm driver` subtest. It calls `requireStartRefusal` without removing the stamp first. The go-driver start rewrites the stamp, so the stamp check at line 267 cannot fail for the llm start. This is not a coverage gap. The reconcile runs on every verb (`cli.go:300`), and the go-driver case now pins it. The only members of the F1 set are the two `requireStartRefusal` callers (lines 301 and 309), and the F1 `fix` named only the go-driver one. If you want the check to stay able to fail for both starts, remove the stamp in the llm case too.

F2: both callers go through `requireStartRefusal`, which now asserts `not-a-mouse-value`. The `wrong-parent seed` case uses `loom step` and not that helper, and the review does not cover it. No other test file calls the helper.

Tool calls (1):
- grep of `requireStartRefusal` and `hubStampPath(` in `internal/loomcli/*_test.go`, to list every caller. My context held only the one test file.

No throwaway repositories created.
