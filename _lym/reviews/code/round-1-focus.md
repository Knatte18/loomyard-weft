---
round: 1
focus:
  - "internal/gatecli/farmdotnetrootmode_integration_linux_test.go `startRootFarm`: the server gets `-test-apt-get` but no `-test-dpkg-status`; settle whether the server's post-install check against the host's dpkg status still refuses the lease when `libicu-dev` is absent, so the test fails or passes by host state."
  - "internal/testkit/farmkit/apt.go `AptStandIn`: settle whether the moved helper behaves as the farmserve original did for every caller (recordings path now module-root-relative, `t testing.TB`, mode 0o755 to 0o700, map-ordered writes), and whether a root-mode server in a user namespace can read and run the program and recordings."
  - "internal/farmserve/apt_integration_linux_test.go: settle whether anything the moved helper left behind is now unused (imports, `aptRecordingsDir`, `filepath`/`os`/`strings`) or whether a comment still describes the stand-in as living in this file."
  - "The test-doc claim in `TestFarmRunOfADotnetFixtureOnARootModeFarmUnderUmask077PassesItsTests` that the run finds only the libraries the machine holds: settle whether the diff bears it out."
  - "The commit's `Root-Cause:` trailer: settle whether it names the defect the diff removes, given the decision record's Idea that a dpkg status holding the packages is an alternative."
  - "Test economy: settle whether the diff adds any test, or whether it only moves the helper and wires one existing test."
---

The decision record holds only the board entry under `## Goal`, so the entry is the measuring stick.
Its Idea names a `-test-apt-get` stand-in for the root-mode test farm as the fix.
