```yaml
lens: fix-way-forward
outcome: reported
```

Task: run the fix-way-forward lens over the fixer's change set (D3, D4 and D5 edits, the acceptance criteria and the support-log Round 2 entry).

No findings.

I checked whether each placement and step the fix introduced can be carried out from the state it names:

- **D5 shared steps:** each shared step uses only what the shared rig holds.
  - The daemon beside a live daemon (`:689`) needs a live daemon, which the shared one provides.
  - The failing-writer steps (`:1595`, `:1826`) need no clock wait.
  - The program client in a non-orch pane (`:2176`) is refused before any mailbox exists.
  - The steps that need a hub but no daemon (`:663`, `:679`, `:1079`) refuse or print help before any daemon call.
- **Seam order:** own-rig steps set and restore the process-global `seam` around each step (`cli_test.go:377-383`), and every step runs serially. So an own-rig step that runs between shared steps hands the shared rig's seam back.
- **Placement coverage:** every top-level `t.Run` of `TestCreelCLI` in the file as read (`:476` to `:2407`) is placed exactly once.
- **D3 skip rows:** a top-level test that never calls `t.Parallel`, with serial skip subtests beside parallel ones, works in Go. Parallel subtests wait until the parent's serial body returns, and `t.Setenv` checks only the test and its ancestors.
- **D4 builders:** the builders named as staying exist at their cited lines and keep their callers, so nothing named for removal or retention is out of reach.

No further tool calls; no throwaway repositories created.
