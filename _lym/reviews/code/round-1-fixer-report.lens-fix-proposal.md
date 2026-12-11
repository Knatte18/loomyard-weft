```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals that the fixer carried out (fix-proposal lens).

**1. LOW: `internal/pairteardown/teardown.go`, `removeGoneLaunchScripts` (F4)**

In a subpath-anchored hub, scripts still leak when the records sibling is gone along with the task worktree, and nothing is logged.

- Case: `AnchorRel` is `sub`, and someone removes both `<hub>/<slug>` and its records sibling by hand before the teardown.
- `NamedWorktree` finds the anchor only in the records sibling's marker (`internal/lymcwd/anchor.go:182`). An absent marker reads as `.` (`anchor.go:196`, `anchorRelOrRoot`).
- The function then hashes `<hub>/<slug>` instead of `<hub>/<slug>/sub`. `os.RemoveAll` on that missing directory returns nil.
- The doc comment says it "deletes the launch scripts of the task worktree called slug". The proposal named an anchor-recording sweep as the fallback for when the anchor cannot be computed.
- This is a narrow case: a normal teardown runs `Down` while the worktree is present.

**2. LOW: `internal/reedengine/spawn.go`, control-character refusal (F7 together with F1)**

For a strand refused by `isPlainFileName`, the way forward names a step that cannot help.

- Case: `reed.json` holds GUID `../x` and a command with a control character, and the launch directory resolves and is writable.
- `stageLaunchScript` returns the composed line because of the GUID.
- The refusal then says to "make the launch script directory ... writable if it is not", which changes nothing.
- The second alternative, `lym reed remove`, still applies. Only an edited record reaches this.

I found no breaking case for the F1 check itself, the F3 guarded path, or the F5, F6 and F8 text. F9 was changed beyond the proposal, so I did not challenge it.

No throwaway repository created.

Tool calls:
- `grep`/`sed` on `teardown.go` and `anchor.go`: my context lacked what `gone` means, where `endSession` runs, and the end of the anchor-marker lookup.
- `grep` of YAML files for state-directory grants (no hits): my context lacked whether a shipped policy template writes the user state directory, which the F3 refusal would then block.
