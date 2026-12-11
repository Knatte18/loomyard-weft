---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed-differently
    reason: "The boardengine test got no t.Setenv; tmuxkit.Main now clears the mark instead, which covers that test and the other tmuxkit packages that expect a spawn, such as the gatecli farm tests the review did not name. The hubgeom test got its t.Setenv as proposed."
  - id: F7
    disposition: fixed
---

## What changed

- **F1** (`7dd5bc00c`): `RefuseHubDaemonInTent` and `RefuseHubDaemonFromSession` take the way forward.
  The creel daemon and dobby name `lym beam start`, the farm sites name `lym gate farm start`,
  and `lym gate farm pair` names its own re-run.
  `PATTERN-closed-area` and the change description follow.
- **F2** (`d3f164d37`, `559d0a76d`): `SpawnDetachedPush` starts nothing inside a tent and logs it.
  `internal/tenting` is imported directly: its dependencies hold no `fabricengine`, and the pattern tests pass.
  No `SpawnDetachedPush` test exists, so no row was added.
  The description's exclusion bullet is dropped.
- **F3**: the change description's blast radius is `hub`; `lym loom validate-description` passes.
- **F4** (`7dd5bc00c`): the background farm start refuses only when a start is due, before the stamp is written.
- **F5** (`7799e9cd2`): `starter.start` and `SpawnSync` log the skip at Info.
- **F6** (`01c21294b`): see the disposition.
  The review left unverified whether the tenter policy keeps `LYM_TENTED`;
  I found no `_tenter/` directory in the Bolt checkout, so it stays unverified, and the change holds either way.
- **F7** (`7dd5bc00c`): `creelcli/doc.go` and `docs/overview.md` say a process inside a tent starts neither daemon;
  the `lym gate farm start` help says the same of the background start.

Red-check: `TestRefuseHubDaemonInTent` (tier0), with the refusal's way forward replaced by a fixed word,
failed in `InsideATent` on both the `RefuseHubDaemonFromSession` and the `RefuseSpawnOutsideArea` assertions.

Gate: tier0 and tier1 pass on the changed packages.

## Self-check

- fix-code-correctness, MEDIUM, the dobby's tick does not start every skipped pair's pusher: fixed
  (comments, logs, `PATTERN-closed-area` and the description no longer say it does; see the gap below).
- fix-code-correctness, LOW, a skipped spawn is recorded as spawned: fixed (merged with the same finding below).
- fix-code-consistency, MEDIUM, the `addOptionsFromEnv` comment omits the tent skip: fixed.
- fix-code-consistency, LOW, a skipped spawn is recorded as spawned: fixed
  (`SpawnStatusPush` reports no spawn and `lym fabric add` records none inside a tent).
  The `push_spawned` report fields of `lym batten cleanup` and `cancel` still read true there,
  as they do under `FABRIC_SKIP_PUSH`.
- fix-proposal, MEDIUM, the dobby's tick claim is false for some pairs: fixed (merged with the first line).
- fix-proposal, LOW, an in-tent anchor change records a push: fixed (merged as above).

A gap the run's parent should know: a pair the dobby's tick does not reach, one with no run it drives and no parent
entry in the push ledger, now keeps commits made inside a tent local until a push of it starts outside a tent.
The review's F2 assumed the tick covers every pair.
Closing it needs a design change, such as the tick reading every pair that holds unpushed commits.

## Disputed

None.

## Deferred

None.

## Rulings

None.
