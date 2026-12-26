---
round: 1
focus:
  - "Separation of the two roots (lymnet/farmserve storageroot.go, serve.go, servedhub.go, language.go, and every language file): trace every path a run of a ram hub writes to (run directory, temporary files, language caches, shared-cache links, prebuilt binaries, tree stores, kept builds, logs, own-user stores) and settle whether any can reach the disk root. Check that the test named by the answer key would fail if one did."
  - "Removal against live runs (farmserve diskroot.go clean, trim, trimLive, cleanBefore, leftBehind; trim.go; scheduler.go): settle whether an item a run holds or may use can be removed, including open files, links from a run directory into the caches, and the window between a grant's look and its mark under the uses lock."
  - "The clean-up orders and timing (diskroot.go cleanDue, clean, holdHub, leaveHub): settle whether the 24-hour rule, unlinked peers, a hub changed to ram (also across a server restart), the operator's empty verb, a disallowed disk and the start sweep each take effect, and what becomes of state held only in memory."
  - "Last use (language.go markPathsUsed and markDependencyDirsUsed, golang.go, dotnet.go, rust.go, buildstore.go, treestore.go): for each kind of item the disk root can remove, settle whether a real daily use moves the time the clean-up reads, and whether the item removed is the same one that was marked."
  - "Grant cost and accounting (diskroot.go space, pressure, record, runBytes; scheduler.go): settle whether a grant can wait on a walk of the disk caches, directly or through a lock, and whether the bound covers run files and caches between measurements, including when a peer's listing fails."
  - "Sizing and fallback (rootrules.go, rootkeeping.go, ramroot*.go, peerengine diskroot.go, peercli diskroot.go): settle whether the default bound, the machine's refusal of disk, the RAM root shrinking until a ram hub runs and growing again, and a ram hub never running on disk behave as the answer key says."
  - "Mixed versions and reporting (farmwire runmessages.go, gatecli farm*.go and status.go): settle whether an older farm or older hub keeps the RAM root and says so, and whether gate status shows size, free space and bound of both roots."
  - "Docs and pattern (docs/gate-farm.md, pattern/PATTERN-gate-farm.md, the package docs): settle whether they agree with the code, and whether the setup scripts the answer key names needed a change the diff does not hold."
---

Seed focus for round 1. No round has been judged yet, so these entries name areas and questions only.

The decision record holds the operator's goal and has empty Scope, Decisions and Acceptance criteria sections, with no Rulings section; the goal text is the answer key. There is no plan directory.
