---
round: 1
focus:
  - "internal/areaengine/hostexits.go, openbeneath_linux.go: does the `window` verb take only a direct-child worktree name, open it with openat2 RESOLVE_NO_SYMLINKS and RESOLVE_BENEATH from a hub-root descriptor, and build the title from the allowed characters only; does nothing else from the area reach Konsole's or the placement child's arguments?"
  - "internal/reedcli/areaattach.go, attach.go and internal/areaengine ChdirWorktree: does the attach take the hub from flags, refuse a hub key that is not the root's, open the worktree beneath the root and fchdir before reading anything, and refuse a descriptor that is not a direct child; does a symlink swapped in after the verb's check never run the linked reed config's tmux?"
  - "internal/areacli/placewindow.go: does the placement child use the area state directory as cwd, read nothing under the hub root, use built-in desktop defaults, and register its run-process records in the state directory?"
  - "internal/areacli/deploy.go, deploygit.go: does `lym area deploy` take repository, deploy and deploy_branch only from the area file, clone and fetch in its own state-directory clone, refuse a commit off the fetched branch naming the wait and `--drop`, refuse without a last deployed commit naming `--since`, show commits and diff stat from the clone, ask confirmation before running the deploy command, and record the deployed commit; are a missing key and the failure paths handled?"
  - "internal/battenshed/land.go, internal/battencli/land.go: does the Land row inside an area record a pending deploy through the verb, run nothing on the host, and print a notice naming `lym area deploy`; does behaviour outside an area stay unchanged?"
  - "internal/hibernatecli, internal/idecli, internal/termwindow: does hibernate reach `systemctl hibernate` only through the verb inside an area, does `lym ide` refuse with its reason, and does `lym reed window` route to the verb without applying any hub config key?"
  - "Scope against D13: does the diff touch anything beyond the packages the record lists, and does every unrelated-looking change in areaengine/protocol.go, supervisor.go and areacli/inside.go belong to a D13 verb?"
  - "Test economy and tiers: do the added tests cover the record's acceptance criteria without duplicating each other, and do Landlock-dependent tests skip naming the missing ABI?"
---

Focus covers the security boundary of each verb first, then deploy flow, then scope and test economy.
