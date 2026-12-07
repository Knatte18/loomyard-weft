Fixed: `TestFslinkOnly_NoRawLinkCalls`.
`internal/farmserve/node.go` now creates the run npm cache's content link with `fslink.CreateDirLink` (commit `fix: link the run's npm cache through fslink`).

Left: no listed failure.
`lym gate test --gate darn-write` exits 0.
It skipped 2 tests for a program not on PATH, the first being `TestNPMLockInstallsOfflineFromTheRunsOwnCache` (`node`), so no real npm install exercised the link here.
