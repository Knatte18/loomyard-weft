---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "Edit (2) was made as an overview Shared Decision that cards 7 to 9 land in one batch. Edit (1), a rig policy for the machine name and hub origin, was not made: the rig's servers read farmkit.Pairing (internal/gatecli/farmrun_integration_linux_test.go:340-343), which names farmkit.Peer and farmkit.Origin, and ProbeFlags' policy already approves those, so a rig policy for the sender's pairing would refuse the rig's own servers. Card 10 keeps farmkit.Peer and farmkit.Origin. Card 9 states that the rig needs no policy of its own."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "connection.queueReport cannot filter by caller key, since farmwire.QueueHolder has no key (internal/farmwire/runmessages.go:226-236) and only the scheduler's holders and queue carry it (internal/farmserve/scheduler.go:366-379). scheduler.report takes the peer name and does the filtering and the other-peers slot subtraction, and connection.queueReport caps Slots at the peer's cap. scheduler.report joins card 7's Edit list, and the added assertion runs through scheduler.report in the TestScheduler cap row."
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed-differently
    reason: "The proposed name <FarmStartScriptPrefix><peer>-<hub> clashes for peer a-b with hub c against peer a with hub b-c, since base names may hold a hyphen. Card 9 adds farmStartScriptPath, naming the script <InstallDir>/<peer>/<FarmStartScriptPrefix><hub>, a directory per peer as the server keys its pairings. renderInstallProgram (internal/gatecli/pair.go:953), which writes the script, joins card 9's Edit list beside renderFarmStartProgram and startFarmOverSSH."
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
---

# Round 1 fixer-report

## What changed

All edits are in `_lym/plan`; `lym loom validate-plan` answers `ok: true` after the last edit. No test was added or changed, so no red-check applies, and no gate runs on a plan.

- **F1, card 7:** `farmServeOptions` honours `-test-policy` and `-test-policy-recheck` only beside `-test-root`; without it `PolicyFile` stays the lymdirs path. The Intent names what the flags skip and what bounds them. Every `ProbeFlags` caller passes `-test-root` (read at each call site: `update_integration`, `probe_integration`, `ramroot_integration`, `handoff_integration`, `pair_integration`, `farm_integration`, `farmrun_integration`, `farmlisten/server_linux_test.go`), so the appended flag still takes effect.
- **F2:** the overview gains a **One batch** decision (cards 7, 8 and 9 land with one gate), and card 7 says why. The rig-policy part is not made; see the frontmatter reason.
- **F3, card 7:** Edit list gains `treeStoreItems`, `buildStoreItems`, `newTreeStore`, `newBuildStore`, `TestBuildStoreKeepsALaterRunsTree`, `TestTrimRemovesEveryKindOfItem`, `TestTreeStoreChecksOutAndListsHeldTrees` and `farmRig.seeTheWorktree`, whose `trees/*/` glob is at `internal/gatecli/farmrun_integration_linux_test.go:1083`. Glyphs resolved with `lym quarry resolve`. The Intent says the walks and constructors use the `<peer>/<hub>` level and that no step migrates an earlier build's `<hub>` stores.
- **F4, card 7:** the Queue report paragraph and the `TestScheduler` row, as the frontmatter reason says.
- **F5, cards 1 and 3:** `Revoke` and `SetServing` take `farmUser bool`; `PolicyNone` is added for a machine that is neither farm-user nor own-user; ports go to `Revoked` only when `farmUser` is set; only `PolicyAwaitsSetup` names the peer setup script; the farm-user fact in `deps` feeds all three verbs. `SetServing` counts the mode it records as the own-user fact.
- **F6, card 7:** the Admission paragraph states that `pairing.Peer` is the sender's own claim and that D5's forced command is the bound.
- **F7, card 7:** `scheduler.measure` joins the Edit list; `measure` and `grantHeads` pick the same request, and the cap is the only new reason to skip a request, so an eligible request that does not fit still blocks those behind it.
- **F8, card 9:** see the frontmatter reason; `newStartScriptRig` and `TestStartScript` read the script and log through `farmStartScriptPath`.
- **F9, card 9:** `runFarmStart` checks the peer choice before its empty-`Farm.SSH` check.
- **F10, card 5:** `FieldNames` rows gain `peer,omitempty`, `origin,omitempty` and `refusal,omitempty`; the `Slots` wording in the card's wire text and `doc.go` line now says the slots the peer can take.
- **F11, card 7:** `serveRuns` sends the first queue report before any lease answer; `offersSlots` keeps the farm-wide count.
- **F12, card 7:** the Intent gives `pairings.go`'s new header text.
- **F13:** card 4 states the tier0 estimate; the overview's tier0 budget line names card 4.

## Self-check

Four forks returned a report each; the reports are saved as `round-1-fixer-report.lens-<lens>.md`.

- fix-consistency, BLOCKING, rig policy for the sender's pairing (cards 9, 10, overview): fixed, reverted as in F2.
- fix-consistency, LOW, card 5 `doc.go` slot wording: fixed.
- fix-consistency, LOW, card 9 `Uses` lacks `farmkit.PolicyFile`: fixed by the revert, since the rig paragraph that named it is gone.
- fix-claims, MEDIUM, `queueReport` cannot filter by caller key and `scheduler.report` is not in the Edit list: fixed, as F4.
- fix-claims, LOW, `-test-root` gate is new to the flag parse: no change; the Intent already says the flags are ignored without `-test-root`.
- fix-proposal, MEDIUM, `<peer>-<hub>` name clashes: fixed, as F8.
- fix-proposal, LOW, empty-SSH refusal unreachable: fixed; card 9 says a hub with neither key has no peer cause to name.
- fix-proposal, LOW, rig policy cap missing: moot after the revert, no change.
- fix-proposal, LOW, earlier store layout on a kept tmpfs: fixed with a card 7 sentence; `openRAMRoot` keeps an already mounted tmpfs (`internal/farmserve/ramroot.go:64`).
- fix-proposal, LOW, queue-report assertion placement: fixed, as F4.
- fix-proposal, LOW, `PolicyNone` and the own-user fact: fixed, as F5.
- fix-affected-set, MEDIUM, store constructors missing: fixed, as F3.
- fix-affected-set, MEDIUM, script writer `renderInstallProgram` and two test reads missing: fixed, as F8.

## Disputed

Nothing disputed.

## Deferred

Nothing deferred.

## Rulings

No ruling reached this round.
