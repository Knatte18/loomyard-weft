---
round: 1
entries:
  - key: tented-merge-stale-head-reverts-own-commits
    status: closed
    finding: F1
    reason: "9dddf86a0: readDirty in merge.go refuses in host mode unless VerifyCommit(HEAD) is own.Tip, via fabriccore.HostMergeHeadRefusal, with the rule rows and subtest asked for"
  - key: linked-records-git-files-written-through-by-host
    status: closed
    finding: F2
    reason: "9dddf86a0 and b495a8194: refuseLinkedRecordsGitFiles lists index, config, packed-refs and refs, UseHostRecords calls it and returns its error, moveOwnRef and ResetMoving check the refs, and doc.go names the objects bound"
  - key: removal-outside-destroy-go-unguarded
    status: closed
    finding: F3
    reason: "9dddf86a0: copyIndex calls removeStageIndex in destroy.go, the guard bans fsx.RemoveBelow( and fsx.RenameBelow(, and no non-test caller remains outside destroy.go"
  - key: fabriccli-imports-shuttle-and-strandbroker
    status: closed
    finding: F5
    reason: "9dddf86a0: fabriccli/tented.go takes InstallHostMergeRunner, implemented by creelcli.RunHostMerge and installed in main.go, refuses when unset, and no fabric package imports the three"
  - key: fabric-parses-git-head-and-merge-head
    status: closed
    finding: F6
    reason: "9dddf86a0 and b495a8194: hostMergeHeads, ResetInPlace and HostHeadOnOwn use dotgit.ParseMergeHead and dotgit.ParseHead, and HostResetHeadRefusal takes the branch name"
  - key: host-conclude-record-not-carried-by-action
    status: closed
    finding: F7
    reason: "9dddf86a0: concludeAnswer sets Record on ActionMergeConclude, runHostMergeConclude reads action.Record, and hostMergeState.record is removed"
  - key: test-support-copied-across-packages
    status: closed
    finding: F8
    reason: "9dddf86a0: internal/testkit/hostrunkit holds the transcript path and write and the host git policy install, and the fabricengine, webstercli and creelcli tests call it"
  - key: hand-written-transcript-and-report-stand-ins
    status: closed
    finding: F9
    reason: "9dddf86a0: both fixtures write the report with runplan.WriteReport (websterengine has no WriteReport) and the transcript is cut from the recording master-fork-running, whose case.yaml names its source"
---
