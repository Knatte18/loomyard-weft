---
round: 2
entries:
  - key: records-root-opened-by-replaceable-name
    status: closed
    finding: F10
    reason: "decision-record.md D6 now opens an os.Root at the records worktree, refuses symbolic-link components, opens the four roots through Root.OpenRoot, and states the swap Bound; the tier 2 smoke criterion adds the replaced _lym and the .lym/logs link to ../reed.json."
  - key: config-admission-misses-machine-crosspair-parent-keys
    status: closed
    finding: F11
    reason: "decision-record.md D4 replaces the category bullets with one rule that admits only a CategoryNone key with no other-category entry under it, and refuses a key no entry covers; Rationale, Bound and the tier 0 criterion (Machine key, Cross-pair key, parent-path unset) follow."
  - key: config-env-marker-leaks-daemon-environment
    status: closed
    finding: F12
    reason: "decision-record.md D4 refuses a --set value holding an ${env: marker, raw or YAML-decoded, citing yamlengine/resolve.go and envsource/envsource.go; D7 gives the child a fixed environment, and the tier 0 criterion pins both spellings."
  - key: argv-slug-in-rows-whose-verb-takes-none
    status: closed
    finding: F13
    reason: "decision-record.md D2 Bound now lists which rows pass a payload or slug positional after --, and says the slug of loom status, drift status and loom resume never enters the argv; the tier 0 criterion pins the loom resume argv."
  - key: board-queue-refused-for-task-strands
    status: closed
    finding: F14
    reason: "decision-record.md D3 no longer lists board queue in Writes (no mention remains), and D3's Bound says the release queue's order stays with the sandbox's orch or the operator because Board.MoveInQueue refuses every other session."
---
