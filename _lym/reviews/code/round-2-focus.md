---
round: 2
focus:
  - "Every push of an archive tag of the code side: does each read the commits origin lacks for a secret file before it sends? Look at DiscardOriginRule (internal/fabriccore/taskbranchdiscard.go) and discardRead.readOrigin (internal/fabricengine/taskbranchdiscard.go), reached by cancelling a run with removal and by board cleanup; OwedTagPushes (internal/fabriccore/teardownchild.go) with teardownRun.readLocalSides (internal/fabricengine/remoteteardown.go); runOwnerTag and handOverParent (internal/fabriccore/handover.go); and any other caller of pushArchiveTag. Where a tag is withheld, does the flow still keep the commits and finish?"
  - "A hand-over of a pair whose code tip, or uncommitted worktree, holds a secret file: does it finish, with records archive, notice and mark, and is the withheld tag named? Look at archiveOwnerTip and ArchiveOwnerTips (internal/fabricengine/ownerarchive.go), HandOverOwnedElsewhere and pushOwedRunCommits (internal/pairteardown/handover.go), handOverNoticeLine (internal/fabriccore/handover.go), and whether RemovePair accepts a code tip that only a local tag holds."
  - "A push refused over a secret file, both of the run branch and of a rescue branch: is the run itself paused when a hub pause already covers it, and is the notice of a failed pause posted once only? Look at prePushCheckOf and pauseOnSecretFile (internal/loomcli/prepush.go)."
  - "Is the commit a retried push sends both current and checked? Look at repushOverOriginContained (internal/fabricengine/pushclassified.go) and the transport retry in stepPush (internal/fabriccore/pushside.go)."
  - "Do the texts that describe the refusal agree with the code: the message of SecretFileError (internal/fabriccore/secretpush.go) against PATTERN-config-key-names, pattern/PATTERN-owner-machine.md and pattern/PATTERN-fabric-boundary.md, the help of the fabric push verb (internal/fabriccli/weft_verbs.go), and the Tests and Left open sections of _lym/landing/summary.md?"
---

The entries follow the areas where the change is expected to move next: archive tags, the hand-over, the pause, the retry and the describing texts.
