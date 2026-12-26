---
round: 2
focus:
  - "Lifetime of a picked thread count against a running listed program: in lymnet/peerengine/gaming.go (SetGaming, ReportGaming, ParseGamingReport, the Overridden state), lymnet/peerengine/cpushare.go and the host script in lymnet/peerengine/windowshost.go, does a count picked while a listed program runs hold until that program ends and no longer? Settle it for a restarted feed whose first report names no program, a report gap over three minutes, a pick made before the program was first reported, two overlapping programs, and a host script that sends no program age."
  - "A host-cpus.json that does not decode (empty, cut, or of a wrong type): from readHostShare in lymnet/peerengine/cpushare.go, do host reports, lym peer gaming changes and the share view all keep working, does the next report replace the file, and are other read errors and the peer record still reported?"
  - "Whether gaming mode's slot limit and the texts about it agree after a count is picked during a program: policyOf in lymnet/peerengine/policy.go, gamingLine in lymnet/farmserve/watchshare.go, lymnet/farmserve/doc.go, docs/gate-farm.md, the comment of GamingState.Overridden, and the output and doc of lym peer gaming in internal/peercli."
  - "The Windows script in lymnet/peerengine/windowshost.go read as code: when a CPU preference is set or cleared on vmmemWSL at the start of a run, and how soon the feed and its follower end after the farm window closes. Does any new round step start a process or break a PATTERN entry?"
---

Round 1 left two MEDIUM design findings open, on the override's lifetime and on the unreadable report file.
The fixes to them, and to the script and the texts around them, are new text that no fresh reviewer has seen.
