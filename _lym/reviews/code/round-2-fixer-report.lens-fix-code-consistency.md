```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the F1 and F2 fixes against their siblings, docs and tests.

Sets left unchecked: none.

no findings

- **F1:** a repo-wide search outside `_lym` for "two interfaces" and similar wording found no remaining claim of two interfaces. The `HubFacts` mentions in `lymnet/peerservice` don't count the interfaces.
- **F2:**
  - `machineinbound.go` (doc comment and refusal text) and `creelengine/doc.go` agree that post time is no longer a clash field.
  - The `stored once` rule in `PATTERN-agent-addressing` now matches that.
  - The searches of `internal/slackengine`, `internal/creelcli`, `lymnet`, `cmd` and the docs found no other list of clash fields.
  - The netkit stand-in already dedupes without post time.
  - The hub-to-hub clash check in `receive.go`, which does compare post time, is a separate path and rightly unchanged.

Tool calls:
1. `git grep` for the F1 wording with a bad exclude pathspec, which errored (my context had only the fixer's search of `PATTERN.md` and `pattern/`).
2. `git grep` for the F2 dedupe claims with the same bad pathspec, which errored (my context lacked a repo-wide search).
3. Both searches rerun repo-wide with the pathspec corrected (same gap).
4. A narrowed dedupe-claim search plus `MachineInboundRetention` users, because the output of call 3 was too long to read whole.
5. `git grep` for "id clash" and "post time" in `slackengine`, `creelcli`, `lymnet`, `cmd` and the docs (my context had not covered those for the clash field list).
