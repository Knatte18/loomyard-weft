```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the change set for findings F1–F7.

1. **MEDIUM**: `internal/orchcli/remotecontrol.go#turnOnRemoteControlForStrand`, the cross-hub trust gate (`if from.Shortname != parsed.Shortname`).
   - An `orch-N` strand of a trusted hub gets authority over another hub's strands, which creel and the PATTERN withhold.
   - The gate is reached by any caller passing `creelengine.IsOrchStrand`, which matches `orch` and `orch-N` (`seam.go:176-178`, `agentname.MatchesRole`).
   - `pattern/PATTERN-agent-addressing.md` "Across hubs" says "authority goes only to the exact orch names of a hub whose repository name `creel.trusted_hubs` lists".
   - `internal/creelengine/receive.go:296` enforces it with `name.Role != agentname.RoleOrch`.
   - The cross-hub branch needs the same exact-role test on `from.Role`. The Long text, `orchcli/doc.go` ("An orch naming a strand of another hub…") and the summary's design decision should then say the exact orch.

2. **LOW**: `internal/creelengine/protocol.go` `VerbPendingCommand` and `queued.go` `PendingCommand`.
   - The new daemon verb is missing from the creelengine package doc.
   - The sibling Go-client-only query verbs are described there (`internal/creelengine/doc.go:133-136`, awaits-reply and open-questions), and a grep of that file for `pending-command` or `PendingCommand` finds no description among them. I grepped for the sibling verbs and `InjectCommand` and did not read the whole file.

No other disagreement found in the orch role, `creelcli/doc.go`, the file-length ratchet or the change description.

Tool calls:
- grep for `rc-on`, the old InjectCommand wording and the sibling verbs in docs: my context lacked the other references and the creelengine package doc.
- grep of `receive.go` trust logic: my context lacked how creel decides which sender role is trusted across hubs.
