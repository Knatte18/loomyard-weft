```yaml
lens: repo-invariants
outcome: reported
```

Lens: repo-invariants. For each card I checked test seams and tier tags, doc text the card falsifies, and whether its gate can pass in card order. Three cards break an invariant that no card lists.

**Per card: each invariant checked, held or broken**

- **Card 1 — lymdirs-host-dirs:** test seams held (constants only, no test). Doc held: lymdirs `doc.go` is extended, and card 7 adds the `PATTERN-lym-files` bullets. Order held.
- **Card 2 — gitexec-wrapped-run:**
  - Tier tag held (tier1, external package).
  - Doc **broken**: `RunWrapped` runs no freeze verb. That falsifies gitexec `doc.go:107` and the `PATTERN-gitrepo-client-boundary` Starting-git rule, and no card lists either.
  - Order held.
- **Card 3 — gitrepo-own-branch-plumbing:**
  - Test seams held: the `Repo.wrap` field has no reflective seam test; `parity_test` compares outputs.
  - Tier tag held (tier1).
  - Doc held: the background's line 29 already names "runChecked or its kin".
  - Order held (After 2).
- **Card 4 — gitrepo-tented-merge-tree:** tier tag held. Imports held: gitrepo already imports lymtemp, and tenting's dependencies exclude gitrepo. Order held.
- **Card 5 — tenting-host-git-policy:** tier tag held (tier0). File length held: `tenting.go` grows by one doc sentence from 986 lines. Doc held. Order held (After 1).
- **Card 6 — fabriccore-own-branch-rules:** held on all three.
- **Card 7 — fabricengine-host-git-verbs:**
  - Ratchet held: the entry is lowered.
  - Destructive guard held: the moved resolvers hold no banned token, and new primitives go in `destroy.go` with their executor rows.
  - Bare-temp scan held: `os.MkdirTemp` has a non-empty dir.
  - Test kit **broken**: the new `internal/testkit/tenterkit` imports `lymbin` and must start a process.
  - Order **broken**: card 7 and card 10 both edit `PATTERN.md` with no After edge between them.
- **Card 8 — fabricengine-host-merge-steps:**
  - Test seams held: `Fabric.own` and `Fabric.host` have no reflective test.
  - Doc held: `doc.go` and `loadMergeState`'s comment are Edit targets.
  - Order held (After 6, 7).
- **Card 9 — broker-gated-args:** seams held. Every Broker implementer is listed: only `strandbroker.Client` and `fakeBroker` implement it (from the earlier `StartArbiter` and `StartKind` search). Order held.
- **Card 10 — strandbroker-host-kinds:**
  - Imports held: no cycle.
  - Doc held: the `PATTERN.md` entry and the closed-request-set bullet are edited.
  - Order **broken**: unordered against card 7 on `PATTERN.md`.
- **Card 11 — tent-code-store-env:**
  - Tier tag held (tier0).
  - Order **broken**: it adds code to `internal/tenting/hostgit.go`, which card 5 creates, with no After on card 5.
- **Card 12 — webster-reset-host-run:**
  - Test seams held: `Geometry.NoFollow` has no reflective test. `TestConfigTemplate` walks `Config`, not `Geometry`. The `TestWire_*` seam tests are named in Uses.
  - Doc held: `PATTERN.md` and `PATTERN-tent-exits.md` are edited.
  - Order held (After 7, 10, 11).
- **Card 13 — broker-run-host-kinds:** held.
- **Card 14 — fabriccli-in-tent-code-store:** tier held (tier0). Doc held: fabriccli `doc.go` and the shed guide are extended. Order held.
- **Card 15 — beam-parent-tips-in-tent:** held.
- **Card 16 — creel-daemon-stage-sweep:** held (After 7, extends `PATTERN-lym-files.md`).
- **Card 17 — tented-merge-task-e2e:** tier held (tier2). Its order is fine, but it inherits the tenterkit break through `tenterkit.Approve`.

**Findings**

1. **BLOCKING · design · card 7 (`plan:internal/testkit/tenterkit#Install`, `#Approve`)**
   - Summary: the new kit `tenterkit` breaks `PATTERN-test-isolation`'s import rules.
     - `Install` builds lym with `lymbin.Build`. `lymbin` is in `kitDeniedImports`.
     - `Approve` runs `tenter tenter approve` as a process. `os/exec` is denied to every kit except `lymbin`, `tmuxkit` and `llmkit`, and `ptykit.Open` only opens a pty; it starts nothing.
     - `internal/testkit/enforcement_test.go` fails as soon as card 7 lands.
     - Cards 8, 12 and 17 build on this kit.
   - Evidence: `internal/testkit/enforcement_test.go:22-30, 63`; `pattern/PATTERN-test-isolation.md:189-191`; `internal/testkit/ptykit/ptykit_linux.go:18`.
   - Fix direction: keep the two helpers in `lymbin`, whose exemption covers `os/exec`, or as test-file helpers in each package. Alternatively, record a new exemption as a declared PATTERN change.

2. **BLOCKING · decision · card 2 (`plan:internal/gitexec#RunWrapped`)**
   - Summary: `RunWrapped` deliberately runs no `lym tenter freeze`, but two texts say every git child runs under freeze while a `git_check` start is registered, and no card changes either:
     - gitexec's package doc (`doc.go:107`).
     - `PATTERN-gitrepo-client-boundary`'s rule ("…while a tenter start with a `git_check` section is registered, it runs under `lym tenter freeze`"), which has the (test) marker, and its `PATTERN.md` entry.
   - Card 2 only Extends `doc.go`, so the existing sentence stays false. The entry is not among the declared PATTERN changes. The decision record's rationale explains why freeze is no guard, but it declares no change to this entry.
   - Evidence: `internal/gitexec/doc.go:107`; `pattern/PATTERN-gitrepo-client-boundary.md:68`; `PATTERN.md` entry `PATTERN-gitrepo-client-boundary`.
   - Fix direction: the parent declares a `PATTERN-gitrepo-client-boundary` change (the wrapped host-git run as a named unconfined-by-freeze spawn), and card 2 moves `internal/gitexec/doc.go` and `pattern/PATTERN-gitrepo-client-boundary.md` under Edit.

3. **MEDIUM · design · card 11 (`internal/tenting/hostgit.go`, `plan:internal/tenting#InCodeStore`)**
   - Summary: card 11 puts `CodeStoreEnv`, `WorktreeEnv` and `InCodeStore` in `internal/tenting/hostgit.go`, a file card 5 creates. Card 11 has no After on card 5, so the two can run in parallel batches and both create the file.
   - Evidence: card 11 Intent ("both sit beside `InsideEnv` in `internal/tenting/hostgit.go`") and its empty After list; card 5 Intent ("The Go code goes in a new file `internal/tenting/hostgit.go`").
   - Fix: add `5-tenting-host-git-policy` to card 11's After.

4. **MEDIUM · design · cards 7 and 10 (`PATTERN.md`)**
   - Summary: both cards edit `PATTERN.md`, rewriting different entry lines, with no After edge between them. Card 7 is After 3, 5 and 6; card 10 is After 9 only. They can land in parallel batches that conflict on the same file. Card 12 is ordered after both, so only this pair is exposed.
   - Evidence: card 7's Edit (`PATTERN.md`) and After list; card 10's Edit (`PATTERN.md`) and After list.
   - Fix: add `7-fabricengine-host-git-verbs` to card 10's After, or the reverse.

**Tool calls**
- Grepped `cmd/lym` and the package tests for lymdirs/pattern scans, field-coverage and reflective seam tests, plus `PATTERN-leaf-packages`: the manifest held no seam or scan tests beyond the guard, ratchet and bare-temp scans.
- Read the `reflect` use in webstercli's `cli_test.go`, the lymdirs uses in `pathrules_test.go`, and the NumField loops over `Geometry`: to settle whether the new `Geometry` and `websterCLI` fields hit a reflective test.
- Read the `PATTERN-fabric-boundary`, `PATTERN-gitrepo-client-boundary` and `PATTERN-test-isolation` background lines and the `PATTERN-lym-files` Temp root section: the manifest had only section headings of the pattern files the cards touch.
- Read `websterengine/config_test.go:40-60`, the gitrepo-client bullets, the testkit enforcement imports and the testkit directory list: to confirm which struct `TestConfigTemplate` walks and the kit import bans.
- Read the enforcement deny list, the `ptykit` API and the freeze mentions in gitexec `doc.go`: to confirm the `lymbin` and `os/exec` bans and the freeze sentence card 2 falsifies.

No throwaway repositories were created.
