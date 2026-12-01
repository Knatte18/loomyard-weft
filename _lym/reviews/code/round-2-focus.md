---
round: 2
focus:
  - "internal/areaengine: check that the lym config directory comes from `standalonestate` alone, with no second directory-name constant or `os.UserConfigDir` call, and that no test file skips by design on an operating system or holds a child-process body as a test function."
  - "internal/areaengine tests and internal/creelengine/peer_linux.go: check that each fake /proc status and cgroup fixture is a recording from the real kernel with its command, date and kernel version beside it, and that the host contract test compares the fields the reader takes."
  - "internal/areaengine/inside.go `Area`, `InsideOtherArea` and `ScopeHoldsProcess`: check that a process with no seccomp filter answers not-inside before the cgroup file is read, that a process reaped mid-scan is skipped, and that a removed scope of another hub's area counts as inside another area."
  - "internal/slackcli/wiring.go `liveHubGeometries` and internal/hubgeom/slackgeom.go: check that an area hub's Slack geometry is built from its registry entry without reading the hub's Bolt shortname file, and that one area hub with no Bolt record cannot fail the whole list."
  - "internal/hubregistry (`areaOff`, `Open`, `Live`), internal/creelcli (`hubDirectory.Record`, `Startable`, the hubs verb) and internal/hubgeom `MakeCreelSocketDir`: check that each production branch the diff adds has a test that fails when the branch is inverted or removed."
  - "_lym/landing/summary.md `## Merge danger`: check the door and the one-word blast radius against every reader of the machine record the diff moves or reshapes."
---

The prior round's gating set was the config directory, test skips, the recorded-fixture rule, cgroup read order, the Slack geometry and the untested branches listed above.
