Task: challenge the proposals behind F1 (`contracts/orchrole/orch-role.md`) and F2 (`_lym/landing/summary.md`).

**Findings**

1. **LOW**: F1's new line `A forward file that no longer exists names an item already settled or past its retention, and needs no action.`
   - It leaves out a third way the file disappears: the question moved to the orch.
   - `settleForward` (`relay.go:267-273`) removes the forward file when creel moves the original to the orch. It then mails the orch an information line saying the question "now stands with you".
   - The original is moved, not settled. So a missing file does not always mean "needs no action". The moved question needs the orch's attention through its own mail, and "settled" does not describe it.
   - An orch that reads the line literally and drops a moved question could stall it.
   - Reworded line: `A forward file that no longer exists was removed after its question was answered, settled or moved to you, or after its retention; the forward itself needs no action.`
   - The same rewording would also cover the reply dropped at `relay.go:182-186` and the creel refusal at `relay.go:197-201`.

2. **No finding** on F2. The reworded phrase `records by path` matches `prune.go:33-37`, where only an entry with a non-empty `Path` counts as live. The older-entries bullet in the same file stays consistent with it.

**Throwaway repositories created:** none.

**Tool calls**
- `grep removeForward` under `internal/autonomyengine`: to find every path that removes a forward file. The context held no call sites.
- `Read relay.go:170-305`: to read what each removal path means for the orch. The context held no `relay.go` text.
