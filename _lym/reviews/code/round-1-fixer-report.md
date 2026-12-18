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
    disposition: fixed-differently
    reason: "The lookup is split from the board read as proposed, but the message is `hub %s does not resolve against lym creel hubs: %w` instead of `lym creel hubs does not list hub %s: %w`: the same lookup also fails when the per-user state directory or the hub registry cannot be read, and the proposed text would report a listed hub as unlisted then."
---

## Changes

- **F1** (`internal/raddleparser/check.go`): the `depends-unknown` detail for another hub's entry no longer writes the `<hub shortname>:<slug>` literal.
- **F2** (`internal/hubboard/foreignhub.go`, `internal/loomcli/raddlecontext.go`): `CheckForeignDependency` takes `requireEntry`, and a filing passes false, so only the form and the hub are checked. The doc comments and the spec say so.
  The review left unverified how `raddle-approve` checks: it calls `CheckRaddleProposal(deps.check, false)` (`internal/loomcli/raddleverbs.go`), so approval still requires the entry.
  A filing through a removed entry does not count the wait as met: an entry this board never saw done is marked gone, and the wait stays until `lym board set-deps` drops it. The spec now says so.
  `CheckForeignDependency` and its wiring still have no test of their own, as before.
- **F3** (`internal/raddleparser/recheck.go`): `RecheckBoard` skips another hub's `board_checked` slug in both the Landed and the Dropped loop. `foreignDependency` moved from `checker` to `BoardContext` so both files use it. The spec's re-check section says so.
  Red-check: with both skips removed, `TestRecheckBoard/WeighedEntryOfAnotherHubNeitherLandedNorDropped` failed, reporting `landed = [ten:release-v1]` and `dropped = [ten:release-v1]`.
- **F4** (`contracts/specs/raddle-proposal-spec.md`): the `depends-unknown` line names every refusal and the filing exception.
- **F5** (`internal/hubboard/foreignhub.go`): the hub lookup runs before the board read, and only a read failure is reported as an unreadable board.
- `internal/raddleparser/doc.go`: the package doc no longer says a foreign wait is always judged against the other hub's board.

Commits: `a3f9a0feb` (the findings) and `e5f73bf95` (the self-check fixes). Each passed `lym gate test --guards` over the changed Go packages and `lym loom lint-comments`.

## Self-check

- fix-code-correctness: no findings. Its note outside the lens, that a pruned wait is not met, is reflected above and in the spec.
- fix-code-consistency, LOW, stale "against that hub's board" in `internal/raddleparser/doc.go`: fixed.
- fix-proposal, LOW, the F2 spec text omits what happens to a removed entry's wait: fixed.
- fix-proposal, LOW, the F5 message reports a registry or state-directory failure as an unlisted hub: fixed.

## Disputed

## Deferred

## Handed to the parent

## Rulings
