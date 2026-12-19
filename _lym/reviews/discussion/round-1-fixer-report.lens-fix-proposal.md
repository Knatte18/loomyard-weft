```yaml
lens: fix-proposal
outcome: reported
```

Lens: fix-proposal. I challenged the reviewer's proposals the fixer carried out.

**MEDIUM: F1's proposal, D5 `internal/creelcli` bullet: "The cross-hub post and read step and the `hubs` steps take the second hub `addHub` copies today."**
The `hubs` steps cannot share one second hub, or one rig.
- Each `hubs` subtest copies several hubs of its own. Line 534 records `up` and `down`, line 550 records `trusted`, `local`, `bare` and `forged`, and line 569 records `gone` and `kept` (`internal/creelcli/cli_test.go`).
- Each `newRig` gets a fresh registry from `registryDir := t.TempDir()` (`cli_test.go:378`), and the `hubs` steps assert on the hubs listed from it.
- If these steps ran over one shared hub and rig, each listing would also show the hubs that earlier steps recorded.

D5 and its criterion ("the second hub for its cross-hub and `hubs` steps") should give the `hubs` steps a fresh registry and the hubs they record, not one shared second hub.

**MEDIUM: F13's proposal, D1 rationale: "a table covers a decision over read facts, never a helper the exported surface already reaches in a tier0 test."**
As worded, this bound forbids most of the tables D1, D3 and D5 ask for.
- Every test in `internal/creelengine` and `internal/slackengine` is tier0, per the support log's explore lines.
- Every moved rule there is reached by a tier0 store, daemon or loop test today. For example, `TestOutboundRead_KnockOffPostMentionsTheOperator` (`internal/slackengine/knockoffmention_test.go:17`) reaches `operatorMentions.due`.
- So the bound contradicts D5's "with the D3 rules as tables" and D3's fold line "`loopWait` … and … `operatorMentions.due` …, pure with no table of their own, each gain one".

The bound needs a reach that is not already true of every rule the cut moves.

**LOW: F6's proposal, D3 `internal/boardengine` skip bullet: the skip cases "become rows of D5's concurrent-writer flow or its push and replay flow."**
The skip cases cannot become plain rows of a parallel table.
- The cases set process environment: `t.Setenv("BOARD_SKIP_GIT", "1")` and `t.Setenv("BOARD_SKIP_PUSH", "1")` (`internal/boardengine/statuspushed_integration_test.go:190`, `:212`).
- The writer tests they would join run in parallel: `t.Parallel()` at `statuspushed_integration_test.go:64`, `:107` and `:148`, the last inside a table.
- Go panics when `t.Setenv` runs in a test or subtest under `t.Parallel`. A skip row in a parallel flow table therefore fails, unless the flow names that its skip rows run serially.

**LOW: F11's proposal, D3 closing paragraph and Scope In: "A rule moved to a new file adds that file to the list".**
- `unboundedWaitFiles` is documented as "files holding an unbounded wait or its driving loop" (`cmd/lym/daemonwakeups_test.go:25`).
- A file that receives a pure wait or retry decision, which D1 asks for, holds neither a wait nor a loop.
- Listing it contradicts the list's own contract and lets a later ticker in that file pass the scan unseen.

The rule should cover only a new file that takes the loop or the wait itself.

I created no throwaway repositories.

Tool calls:
- One grep over `cmd/lym/filelength_test.go`, `cmd/lym/daemonwakeups_test.go`, `internal/creelcli/cli_test.go` and `internal/boardengine/statuspushed_integration_test.go`. My context lacked the file-length cap and shrink rule, the wait list's contract, the registry and hub use of the `hubs` subtests, and the skip test's `Setenv` and `Parallel` use.
