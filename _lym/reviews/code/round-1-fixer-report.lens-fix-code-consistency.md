```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the F1–F8 change set against its surroundings and sibling sets.

**Findings with an unchecked set:** none. F6 and F8 are single sites in this lens. I found no other reader affected by F1: `creelseam.go` already separates injects by `Kind`, and `reportengine/replies.go` keys on `ExpectReply`.

1. **LOW**: `internal/tenderengine/stopped.go`, `sendStop`, the new way out "close the menu open in its pane".
   - The orch role's relay rule does not cover it. `contracts/orchrole/orch-role.md:163` says "A way out that clears a pane's input box or answers in a pane is the operator's: relay it."
   - Closing a menu is also a hands-on-pane step, but a menu-only notice now matches neither case, so the orch is not told to relay it.
   - The sibling line needs "closes a menu" added.
2. **LOW**: `internal/orchcli/notify.go`, the new `NotifyAskerHalt`, which routes through `askerOrchStrand`.
   - Two nearby descriptions still say that route carries only holds.
   - `notify.go:247` says "answers the orch strand a hold notice of location goes to".
   - `internal/orchcli/doc.go:177` says "`NotifyAsker` routes a hold notice to the orch the held agent's own question reached" and names no route for a stopped-session notice.

Tool calls:
- grep for `.Event ==` and `"posted"` readers: my context showed only some consumers of posted log entries.
- grep for first-revive wording: twins of the F8 comment were not in my context.
- grep for the notifier names and way-out wording in docs: those doc sites were not in my context.
- read `internal/orchcli/doc.go` lines 162–185: the package doc's notifier section was not in my context.
