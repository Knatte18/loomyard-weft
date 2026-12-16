# The lymnet module: its base counterparts, test harness and gate, with the network-layer packages moved in

`lymnet-module-base` · Task · enhancement, farm, gate, testkit, deploy, pattern, docs · running · Plan-Burler-Review

Decision record: [Sketch](decision-lymnet-module-base.md)

Filed from the Sketch `farm-own-boundary`.

Takes: The Sketch's decision record. Code facts the record does not state: internal/peerengine (1535 lines, tests 602) imports fsx, lock, lymdirs, shell, state, farmcore and lymrelease; internal/lymrelease (1357, tests 999) imports fsx, lock, logger, lymdirs, lymtemp, proc, standalonestate and state; internal/farmcore (979, tests 621) imports nothing of lym; the farm part of internal/testkit/releasekit imports lymdirs and lymrelease. Outside importers to rewire: peercli, gatecli, machinecli, cmd/lym, viewcli, quarrycli and tools/deploy. internal/impactset runs `go list ./...` from one module dir (derive.go:61, guards.go:137, mains.go:33) and falls back to Whole for a nested-module path (derive.go:70-100); gatecli/scope.go and gomodule.go:135-155 already carry a module dir per target set; farmlisten reads one root go.sum (dependencies.go:37, :104); the scans walk through internal/testkit/scankit from hardcoded Roots (about 18 cmd/lym tests), the os/exec ban is internal/testkit/enforcement_test.go:46, the file-length ratchet cmd/lym/filelength_test.go, the test-main scan cmd/lym/tmuxisolation_test.go; tools/deploy/main.go:152-170 and internal/testkit/lymbin/lymbin.go:88-95 build ./cmd/lym from the root, where the replace resolves.
Delivers: D1 whole: lymnet/ with go.mod at github.com/Knatte18/lymnet, the `go` line equal to lym's, lym's go.mod requiring it at v0.0.0 with a replace, no go.work. D4 whole for the concerns the network layer needs: one owner package each for tolerant JSON records, locks, temp directories, links, file watches, process starts and their logging, git on its tree store and the path names under handed-in base directories, built on the versions lym's go.mod requires; the farm server's slot pool counterpart is lymnet-farm-layer's. D5's test main, tier check and plain test-support package (the farm part of releasekit moved in); the starter package and its helper roles are lymnet-farm-layer's. D7 whole but the starter exemption: lym gate test with no target and with ./lymnet/<pkg> runs module packages, impactset placing a module file, a farm run provisioning every module's go.sum, and every repository-wide scan, the tier lint, test-main scan, testkit scans, owner scans and file-length ratchet among them, covering lymnet with the counterparts as owners. Moves internal/peerengine, internal/lymrelease and internal/farmcore into the module with a tool and rewires them onto the counterparts, and every lym importer onto the module. D18's step for the docs this part makes stale: docs/overview.md's package names for the moved packages. PATTERN-file-length and PATTERN-test-speed.
Exports: The counterpart owner packages, called by the moved peer, release and farmcore packages in this part; the moved packages' existing APIs under their new paths, called by peercli, gatecli, machinecli, cmd/lym, viewcli, quarrycli and tools/deploy in this part; the module's test main and tier check, called by every module test package in this part.

The part changes these packages:

- lymnet (about 2600 changed lines)
- internal/impactset (about 200 changed lines)
- internal/gatecli (about 250 changed lines)
- internal/farmlisten (about 120 changed lines)
- cmd/lym (about 400 changed lines)
- internal/testkit (about 60 changed lines)
- internal/testkit/scankit (about 40 changed lines)
- internal/testkit/tiergate (about 30 changed lines)
- internal/machinecli (about 40 changed lines)
- internal/peercli (about 30 changed lines)
- tools/deploy (about 30 changed lines)
- . (about 20 changed lines)
- pattern (about 40 changed lines)
- docs (about 20 changed lines)
