---
round: 1
focus:
  - "internal/burlerengine/gitconfig.go keyMayRedirectPush: settle whether treating remote.<name>.fetch/push and branch.<name>.remote/pushremote/merge as push-neutral is sound, including keys with dotted subsection names, no subsection (e.g. branch.remote), and case handling."
  - "internal/burlerengine/cluster.go config case: settle whether the `others` computation (args minus words equal to keys) still catches redirect keys in non-key positions such as option values and values equal to a key word, and whether `keyMayRedirect` for rename-section/remove-section covers every renamed or removed section."
  - "readGitConfigArgs: settle whether the new namesSections result is correct for abbreviated options (--rem, --ren), the `remove-section` subcommand, and the subcommand form with a leading option."
  - "Scope against the answer key: the issue asks that a push to a bare repo created in the same command (with variable `d=`) be placed; settle whether the diff solves that root cause or only loosens the config-key check, and whether the variable-path resolution case is exercised by the test."
  - "cluster_test.go: settle whether the replaced test case ('push after a branch key that may redirect it') removed coverage that still matters, e.g. a branch.<name>.remote redirect with a push naming a destination, and whether the new cases fail without the change."
  - "Comments in cluster.go, doc.go and gitconfig.go: settle whether the new wording matches the code and the repository's comment conventions, and whether doc.go and the cluster.go comment agree."
---

Seed focus for round 1 over the four changed files in internal/burlerengine.
