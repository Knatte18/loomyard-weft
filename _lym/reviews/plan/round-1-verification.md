---
round: 1
entries:
  - key: chase-move-single-answer
    status: closed
    finding: F1
    reason: "No fix commit, uncommitted plan diff: card 1 narrows nextChaseMove to the pre-effect answers and keeps nudge, piecer, sendOrch, the in-flight hold, post, resend and chase-again in chaseStall in today's order, matching knockoff.go"
  - key: stall-facts-move-reads-and-medians
    status: closed
    finding: F2
    reason: "Uncommitted plan diff: card 2's judgeOverrun takes no bound so overrunBound runs only on open-if-past-bound, settlingLive and DriverAlive stay conditional, and runStallFacts lists halt key, lifted time and stop stalls with the ok=false returns"
  - key: first-pass-outcome-needs-side-effects
    status: closed
    finding: F3
    reason: "Uncommitted plan diff: card 3's firstPassOutcome takes only claimed and exit kind, oweCatchUpForStart and syncBoardForStart run only for their own answers and fall through to the refusal, and card 8 holds the fallthroughs"
  - key: fast-lane-going-set
    status: closed
    finding: F4
    reason: "Uncommitted plan diff: card 3's fastLaneOrder takes tasks, lanes and worktree with no going set, startReady keeps projectRunGoing per candidate, and card 8 holds the run-going case"
  - key: binary-restep-interleaved-reads
    status: closed
    finding: F5
    reason: "Uncommitted plan diff: card 18's binaryRestepAction holds only the terminal choice over changed, recorded, dirty and attempts, with the earlier skips, backoff and build reset left in binaryRestep in code order"
  - key: rule-facts-drop-read-short-cuts
    status: closed
    finding: F6
    reason: "Uncommitted plan diff: cards 4, 5, 12, 13 and 18 keep every named read at today's point, including LoadConfig, agentDeadline, ReadListing, reached-parent, the window and status-decode errors and progressTime"
  - key: predrive-pause-tests-checks-lost
    status: closed
    finding: F7
    reason: "Uncommitted plan diff: card 14 adds the seeded-admit, missing-seed, built-shed, parked-verdict, failed-read and act-verdict wiring cases and names each TestPreDriveCheck subtest with its case"
  - key: wiring-cases-missing-catchup-hubslots
    status: closed
    finding: F8
    reason: "Uncommitted plan diff: card 14 adds After cards 11 and 12, the three catch-up refusal cases and the HubSlots case with writeBoardHub moved to the rig, and card 17 names what they cover"
  - key: file-length-ratchet-not-lowered
    status: closed
    finding: F9
    reason: "Uncommitted plan diff: cards 13 and 18 edit cmd/lym#fileLengthRatchet and their Intents lower or remove the arm.go and innerrun.go entries"
---
