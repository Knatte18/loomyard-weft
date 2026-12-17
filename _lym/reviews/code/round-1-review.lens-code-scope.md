```yaml
lens: code-scope
outcome: reported
```

Task: trace each change in the diff to the decision that asks for it (lens `code-scope`).

**Per change**

| Change (cards) | Traces to |
|---|---|
| `lymnet/go.mod`, `go.sum`, root `require` and `replace`, `go.mod` guard test (1, 2) | D1; D4 for the pinned versions |
| `tiercheck`, `testmain`, tiergate parity test (1, 4) | D5 |
| `filelock`, `tempdir`, `records`, `spawn`, `links`, `watch`, `gitstore` (4–9) | D4 |
| `netdirs`, `lymdirs` aliases and deletions (10, 16) | D4 (path names) |
| `netstate`, `spawn.SetLog` in `main`, `TempDir` handed in (6, 11) | D4 (names under handed-in base directories, logging) |
| Contract test moved to `farmlisten` (12) | D5 (release tests that stay in lym) |
| `farmcore`, `lymrelease` and `peerengine` moves, `netkit`, importer rewiring (13–15) | Goal "Moves …"; D4; D5 for `netkit` |
| `peerengine` setup-script test gains a quoted path | forced by the new `shellQuote` (15) |
| `impactset` nested modules; `RequiredTier` reads `tiercheck` (17) | D7 |
| Gate: `nestedmodules.go`, `tiers.go`, `targetpath.go`, `scope.go` (18) | D7 |
| `gateEnv` moved to `gateenv.go` | forced by the file-length cap: `run.go` would otherwise pass 1000 lines |
| Green record per module, `gatecore/green.go` (19) | D7 |
| `farmlisten` reads every module's `go.sum`, farm test, related comments (20) | D7 |
| Rooted scans and testkit scan walk `lymnet` (3, 21) | D7; D4; D5 (module test support barred from lym) |
| Module owner scan (22) | D4 acceptance |
| Test-only-code and cross-compile guards (23) | D7 (every repository-wide scan) |
| File-length ratchet and `PATTERN-file-length` (24) | D7; Added: Shorter PATTERN-file-length text |
| `PATTERN-test-speed` (25) | Added: Shorter PATTERN-test-speed text |
| Tier-lint, loom and `linttiers` message texts | forced by `tiercheck` |
| `docs/overview.md`, `docs/languages.md`, `pattern/` background files | D18 step in the Goal; forced doc updates |

**Per decision**

| Decision | Changes that build it |
|---|---|
| D1 | module creation and the `go.mod` guard |
| D4 | owner packages, `netdirs`, owner scan, widened scans. The slot pool and `PATTERN-network-module` are left to the later part (Goal "Delivers"; plan's "what-waits-for-later-parts") |
| D5 | `testmain`, `tiercheck`, `netkit`, test-main scan, testkit import scan. The starter package, helper roles and `farmkit` move are left to the later part |
| D7 | `impactset`, gate, green record, farm `go.sum`, scans, ratchet |
| Added F14 (creel mail) | nothing to build; the diff touches no creel code |
| Added F15 (root steps) | nothing to build |
| Added: PATTERN-file-length text | `PATTERN.md` line matches the declared text |
| Added: PATTERN-test-speed text | `PATTERN.md` line matches the declared text |
| Added F2 (`farmkit` exemption) | the `moduleTestkitImporter` constant in `internal/testkit/enforcement_test.go` |

**Findings:** none. I found no unrequested change, and no decision in this part's share that the diff leaves unbuilt. The `lymdirs` result matches cards 10 and 16: 14 names are aliases and 12 are deleted.

**Tool calls**
1. Read plan cards 21, 16 and 10: the manifest held only the overview, not the cards' scan list and name lists.
2. Read the `stopclass` level scan, agent-messaging scan and plan-verify site check, which still do not walk `lymnet`: the manifest held only their grep lines. Card 21 exempts the first and third by kind, and the second reads only lym's prompt `testdata`.
