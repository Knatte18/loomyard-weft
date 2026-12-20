---
round: 1
focus:
  - "internal/heddleengine/render.go `read`, shipped.go `readLayers`, store.go `loadFile`: list the normal hub states in which a store file is legitimately absent or empty (no repository entry yet, heddle.lym_override set with no override file) and settle whether a session launch in each still waits on the Bolt lock, and so whether the issue's failure is closed."
  - "internal/heddleengine/render.go `read`: check the claim that an unlocked read sees the old store or the new against every writer of these files (store saves, override saves, verbs that change more than one file, git operations in the Bolt checkout), including whether a mix of files from different moments, or a file caught mid-rewrite that still decodes, can be kept."
  - "internal/heddleengine/shipped.go `readLayers`: the heddle config is loaded inside the unlocked read but is not part of `whole`; settle what an absent, blank or half-rewritten config does to the layers a lock-free read keeps."
  - "internal/heddleengine: check the changed `ReadLayers`, `Load` and `LoadOverrides` paths and their callers for any change in error or warning behaviour, including the override warning and an override file that fails to load."
  - "Root cause against the decision record's goal: it asks what holds the Bolt lock that long and names retrying before a launch drops entries; compare the commit's Root-Cause line and the diff with that, and check whether every launch-time read of the store goes through the changed path."
  - "Tests in internal/heddleengine/render_test.go and internal/heddlecli/cli_integration_test.go: check that each still checks what its name says, and that the override-layer and `FileEntries` locked fallbacks are exercised."
  - "Comments that describe the locking contract (`read`, `ReadLayers`, `Load`, `LoadOverrides`, `BoltLockWait`, and any package documentation or PATTERN text about heddle reads): check they agree with the new behaviour."
---

Seed for round 1: the diff is one commit that makes heddle store reads lock-free when the files are whole.
The entries above point at the places where that change could fall short of the goal or break a read; none states a verdict.
