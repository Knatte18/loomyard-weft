```yaml
lens: fix-affected-set
outcome: reported
```

Task: rerun F1's search (every `internal/loomcli` test that decodes an envelope from a real `lym` subprocess's combined output) and check that the rewritten Design decisions bullet covers all of them.

Unchecked findings: none (F1 is the only one).

**LOW: the F1 set is still missing a member.**
- **Changed text:** `_lym/landing/summary.md`, Design decisions, the rewritten bullet "`internal/loomcli/smoke_prebootstrap_integration_test.go` also decodes a `lym` subprocess's combined output as one envelope, … this change leaves them as they are."
- **Summary:** the bullet names only the pre-bootstrap sites, but `internal/loomcli/jacquardrecord_integration_test.go` also decodes the whole combined output of a real `lym loom start` refusal as one envelope.
- **Evidence:** `jacquardrecord_integration_test.go:100` runs `out, code := runLymVerb(t, exe, worktree, "loom", "start")`, and `runLymVerb` returns the combined output of `runLoomCLIWithEnvNoFatal`.
  `:106` then calls `envelope.RequireErr(t, out, refusal)`.
  `envelope.Parse` (`internal/testkit/envelope`) runs a JSON decoder over all of `out` and rejects non-JSON text before the envelope or a second document after it.
  The neighbouring subtest at `:136-138` takes only the last line because "The hub reconcile logs a warning about the same board ahead of the envelope".
- **For the rewording:** I did not trace whether the `:100` refusal can reach tmux or log a warning. It expects exit 1 and no status file written (`:102`, `:116`).

The other sites add no member. The `loom step` decodes at `smoke_prebootstrap_integration_test.go:280` and `:325` scan line by line rather than decoding the output as one envelope. The `envelope.*` calls I saw in `circling_integration_test.go` and `peers_integration_test.go` read what looks like an in-process buffer.

Tool calls (3 of 6):
1. Grep over `internal/loomcli/*_test.go` for decoders and subprocess runners. My context held only a search that missed the `testkit/envelope` helpers.
2. Grep of `envelope.`/`runLymVerb` in four integration tests, plus the `testkit/envelope` functions. Neither the kit nor those call sites were in context.
3. Grep with surrounding lines of the callers in the `jacquardrecord`, `circling` and `hubevents` integration tests. Those bodies were not in context.

I created no throwaway repositories and changed no files.
