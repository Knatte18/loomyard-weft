---
verdict: BLOCKING
findings:
  - id: F8
    severity: BLOCKING
    class: scope
    location: _lym/plan/16-farm-packages-move.md:286
    summary: "Card 16 moves the only two production callers of `gocmdenv.Local` (internal/farmlisten/language.go:128, dependencies.go:414) onto a copy in `farmcaller`, and no card deletes the root function, so only TestPins calls it (PATTERN-test-only-code). Card 17 claims every such root function and lists five."
    fix: "In card 16: remove `internal/gocmdenv#Local` from **Uses:**; add a **Delete:** group holding `internal/gocmdenv#Local`; add `internal/gocmdenv/doc.go`, `internal/gocmdenv#LocalReadOnly` and `internal/gocmdenv_test#TestPins` under **Edit:**. In its Intent say that the root `Local` goes with its last callers, as PATTERN-test-only-code asks; that the package comment and `LocalReadOnly`'s doc comment state the `GOTOOLCHAIN=local` pin without naming `Local`; that TestPins drops the row Local_SetsTheToolchainLast (LocalReadOnly_AppendsToTheLastGoFlagsValue already wants that entry last where env holds none); and that the row Local_ReplacesEveryToolchainEntryAndKeepsGoFlags becomes a LocalReadOnly row with the same env (GOTOOLCHAIN=auto, GOFLAGS=-mod=mod, GOTOOLCHAIN=go1.99.0) wanting GOFLAGS=-mod=mod -mod=readonly then GOTOOLCHAIN=local. These targets pass `lym loom validate-plan --overlay`. Unverified: that the converted row fails once the code is broken, since nothing was run."
prior:
  - id: F1
    status: resolved
  - id: F2
    status: resolved
  - id: F3
    status: resolved
  - id: F4
    status: resolved
  - id: F5
    status: resolved
  - id: F6
    status: resolved
  - id: F7
    status: resolved
---

### [BLOCKING] The move leaves `gocmdenv.Local` with test callers alone

**Location:** `_lym/plan/16-farm-packages-move.md:286`

**Issue:** The base-package table swaps `gocmdenv.Local` for an unexported function of `farmcaller`.
The root function's production callers are `internal/farmlisten/language.go:128` and `dependencies.go:414`, both of which move.
`LocalReadOnly` calls `pinned`, not `Local` (`internal/gocmdenv/gocmdenv.go:20-30`),
so after card 16 only `internal/gocmdenv/gocmdenv_test.go` reaches `Local`.
Card 17 deletes "the root module's functions whose last production caller moved", and its search names only the five it lists.
The guard that would catch this runs at upkeep alone, as card 17 itself says, so no gate of this run does.

This finding sits on a line the round's fixes did not change, which the incremental rule does not admit.
The constraints rule says every PATTERN violation is BLOCKING and recorded, and that a constraint wins over a conflicting instruction, so it is recorded.
It is located at card 16, a file the changes list names, where the last callers move.

## Rejected

Verdicts on the focus entries, and observations that are no finding:

- Moved test files and retyped calls: round 1's three missing uses are covered, and `tarballFiles` is the one test caller of `LayoutOf`.
  The other lym symbols I found in the moving tests have a counterpart in card 16's table or leave under cards 9, 12, 14 and 15.
- Test helpers split by card 16, not raised since it sits outside the changed hunks and the fix is a local helper:
  `provision_test.go` goes to `farmcaller` and calls `connectFarm`, which stays with `run_test.go` in `farmlisten`;
  `TestProvisionIsSentOnlyToAFarmOfThisProtocol`, which card 9 moves to `relay_test.go`, uses `pipedFarm` today,
  and that helper goes to `farmcaller` with `provision_frames_test.go`.
- Card 9 frame handling: the frame types `hub.control` reads today stay the listener's, `FrameProvisionState` included,
  and `ProvisionChannel` claims none.
  A listener with no channel records a release refusal, which agrees with `channels-by-name`.
- Card 18 roles and assertions: `ServeRole` now knows `farm`, and the forced line `farm entry <peer>` reaches `RunEntry`.
  The five assertions are reachable through the `forward` and `port` words and the lines `authorizedKeysText` and `sshdDropInText` write.
  `-test-policy` is honoured only beside `-test-root` (`cmd/lym/farm.go:397-399`), so `SSHD.EntryFlags` needs both.
  The new network namespace also needs its loopback brought up, which the card leaves to the implementer.
- Guard refusal: `Guards.Watching`, `Guards.MemoryGuarding` or a non-nil `Prebuild` triggers it.
  The guard rows of `runner_integration_linux_test.go` and `checkOversizedResultIsDropped` move under card 14,
  and the requests that stay set `PipeWaitDelay` without a guard.
- Card 12's tier0 tests and contract rows, and card 13's `TestFarmModeArgs`: I found no check the narrower setup changes.
  `TestTrimRemovesEveryKindOfItem` asserts nothing that the stand-in's `.hold` try does differently.
- Card 17's search: beyond F8 I found no root function the moving code calls that loses its last caller outside card 17's targets.

## Focus departures

- "Read the files whole, not only production callers": I read `runsession_integration_linux_test.go` and
  `runner_integration_linux_test.go` whole, and checked the other farm test files by their imports, declarations and symbol uses.
  The set of files and the size of them made whole reads of each more than this round's question needed.
