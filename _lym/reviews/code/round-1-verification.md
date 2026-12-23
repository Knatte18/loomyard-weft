---
round: 1
entries:
  - key: merged-pr-landed-without-parent-holding-work
    status: closed
    finding: F1
    reason: "bfc8c5403: Status carries Base and MergeCommit, beamOnUpstream and mergedWithEveryCommit refuse another base, landMergedBeam lands only if parentReceivedMerge, tests updated (b2432f693 leaves a wrong 'whichever branch took the merge' comment on judgeParentMerged, not blocking)"
---
