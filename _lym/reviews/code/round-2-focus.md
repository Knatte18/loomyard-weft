---
round: 2
focus:
  - "internal/areaengine/session.go hub-wide role list and NarrowsToPair: does every role whose session starts a strand through the hub's tmux server (including the card gate's cold fixer via `lym gate card-verify`, and webster's `lym webster fix-verify` verify fixer) keep the area's domain, and do the docs and TestSessionDomain rows match the list?"
  - "internal/areaengine/session.go SessionLaunchLine and internal/shuttleengine/areasession.go inAreaSession: is the lym binary in the pane line resolved through selfexec.LymBinary, and does every caller of inAreaSession handle the new error path?"
  - "internal/areaengine/session.go SessionRuleset: which rule covers the area root, and can a narrowed session still unlink or replace the hub's tmux socket under `tmux-<uid>` or read other sessions' files under that root?"
  - "internal/creelcli/spawn.go spawnDaemon: can a creel daemon start from inside a narrowed session, and if a guard refuses it, does the caller report the refusal to the hook instead of retrying?"
  - "Resume of a stored task strand: does a strand whose lines were stored without the area wrap resume with the hub's whole domain, and does the diff or its docs say so, with the session-end tail's `lym reed remove` kept outside any narrowing?"
  - "Prime-worktree sessions and the Bolt checkout grant: does each session role get only the folders its role needs, and is any wider grant (all prime roles hub-wide, whole Bolt checkout writable) justified per role in NarrowsToPair's doc comment and docs/overview.md?"
  - "internal/areacli/attach.go exitCodeOf and internal/areacli/session.go runSession: does the wait-error message read correctly for both the attach client and the session provider?"
  - "New tests in internal/areaengine/restrict_linux_test.go and internal/areacli/session_test.go: does each duplicate the coverage or tier gate of an existing broad test in the same package, and could it be a subtest or row there?"
---

The focus covers the areas round 1 found weak.
Entries name where to look and the question to settle; none states a verdict.
