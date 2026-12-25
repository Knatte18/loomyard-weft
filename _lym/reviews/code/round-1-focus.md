---
round: 1
focus:
  - "lymnet/peerengine/windowshost.go: read the rendered PowerShell as PowerShell 5.1 would run it, since the tests only match substrings. Settle whether each changed statement parses and behaves as meant, including the settings line of feedInstallCommand, the `$heard` array passed to `wsl.exe` (empty, one entry, many), the HashSet returned by Read-LocalNetwork, the `$lan` state written from inside functions, and the `break` statements."
  - "windowshost.go, localNetworkFunctions: settle the socket's life across calls and failures. Cover what is lost or kept when the socket is closed and reopened, the callers' real intervals (the feed's ten rounds, the farm loop with and without gaming programs), a failed firewall, bind or group join, a host with no private address, and which adapters Get-LocalAddresses leaves in."
  - "lymnet/peerservice/hostnetwork.go with discovery's calls of LocalNetwork: settle whether the three-minute expiry, the once-per-exchange delivery and the one-exchange delay of Announce hold against how often discovery calls Listen and Announce and how long a heard machine stays listed. Include peer service start, sleep or resume, a stopped farm window, and Close racing an exchange."
  - "Goal against the diff: trace whether one `lym peer join <user>@<machine>` from a laptop reaches a Windows farm (announced port, host key, firewall and port forwarding on the host), whether the two then find each other at a new address, and whether `lym peer list` on the Windows machine shows what was heard, on a farm and on a send-only machine."
  - "The record's limits: settle whether anything now starts WSL or the farm unasked (the longer-running feed task and its check before each call of `wsl.exe` in particular), and whether an announcement or an exchange shows or changes more than multicast.go did, including what `lym farm local-network` accepts and stores from packets any machine on the network can send."
  - "Existing setups: settle what a Windows host still on the earlier script revision, and a distribution whose peer service or `lym` is older or newer than the host script, get told by the messages, and whether every such way forward (hostnetwork.go errors, FeedWayForward, docs/gate-farm.md) is true for farm, send-only and own-user machines."
  - "Comments, docs and pattern text changed or left near the change (windowshost.go, windowssetup.go, peerservice/doc.go, PATTERN-peer-join.md, PATTERN-daemon-wakeups.md, docs/gate-farm.md): settle whether each claim matches the code, and whether any unchanged sentence elsewhere still says a WSL machine is hidden from the local network."
---

Seed pass for round 1; nothing has been reviewed yet.
The decision record holds only the board goal, with no rulings and no plan, so the goal section is the answer key.
The entries lean toward the PowerShell host scripts, which the diff's tests check only by their text.
