---
round: 2
focus:
  - "internal/fabricengine tented merge-in (merge.go readDirty, hostmerge.go runHostMergeStart and writeHostMerge): for each worktree state the confined session can produce without a code-store write, including HEAD detached at or switched to an older commit, does the dirt check judge against the same commit the index is moved from, and can the merge commit drop own-branch work?"
  - "internal/fabricengine host runs: for every git command the host runs unconfined against the records repository or a git dir the session can write (merge, status reads, webster reset records commit), which files and directories does it write, and is a planted link at each one refused before that command or named as a bound?"
  - "internal/fabricengine/destroy.go, the host-git executors and their callers, internal/fabricengine/hostgit.go copyIndex, and cmd/lym/destructiveguard_test.go: does every destructive primitive live in destroy.go and is each banned elsewhere by the guard, and which of the containment, ownership, dirtiness and force checks of PATTERN-fabric-boundary does each executor make?"
  - "internal/fabriccli/tented.go and the wiring that installs its host-run dial: what does fabriccli import from above fabric, how does it compare with the Fabric isolation text of PATTERN-fabric-boundary, and what happens when nothing is installed?"
  - "internal/fabricengine/hostmerge.go, hostgit.go, internal/fabriccore/hostrun.go and mergeflow.go concludeAnswer: does fabric parse any git output or on-disk format itself (PATTERN-gitrepo-client-boundary), and does every runner input travel in its action (PATTERN-fabric-core)?"
  - "internal/fabricengine/hostgit.go ResetMoving, hostreset.go HostResetOwnBranch and internal/webstercli/reset.go: for each step that can fail before or after the branch swap and the push, what is left moved, what does the message say, does a re-run succeed, what way forward is named, and is origin read while the hub's push skip is set?"
  - "Behaviour a tent changes against the in-process path: every caller of MergeTree, including internal/fabricengine/landingchain.go BuildLandingChain, that uses the tree after return, and every value a tented fabric step drops on its way through internal/loomcli/brokerrun.go to the envelope, including the unresolved paths of merge --continue."
  - "internal/webstercli/hostreset_test.go, internal/creelcli/smoke_broker_hostruns_test.go and the broadhost tests of internal/fabricengine: is any support copied between packages (PATTERN-test-isolation), and is any agent transcript or report written by hand where PATTERN-test-stand-ins asks for a recording or the writer of the format?"
---

The questions cover the areas of `git diff 3b248e4651315efd0a907d1a35261791caee6ef4..HEAD` that a fix is likely to change.
A fix is new text, so each area is worth a fresh read, including the neighbouring call sites.
