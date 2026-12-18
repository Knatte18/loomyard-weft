---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
---

# Fixer-report, round 1

F3 is a `decision`-class finding held by the parent, so it is left out.

## Changes

- F1, F2 (`lymnet/farmlisten/release.go`, `lymnet/farmlisten/deploy.go`, one commit):
  - `releaseFetch` gained `running`, set in `keepRunning` beside `keeping`.
  - `signKeep` decodes the offered manifest and returns false unless its `Serial` equals `fetch.running`, so another offer falls through as an ordinary offer.
  - `errFetchNotSent` is new. `awaitParts` wraps a failed fetch send with it, and `keepRunning` logs and returns without setting `fetchFailed` when `errors.Is` matches.
- F4 (`lymnet/farmwire/messages.go`): the `ReleaseFetch` doc names an offered release or the one the farm runs.
- F5 (`lymnet/farmlisten/doc.go`): the package doc names a waiting offer and one waiting fetch of the running release.
- Self-check follow-up (`lymnet/farmlisten/deploy.go`): the `keepRunning` doc names the unsent-fetch exit.
- Gate: `lym gate test --guards ./lymnet/farmlisten ./lymnet/farmwire` passed. `lym loom lint-comments` was clean.
- No test was added or changed, so no red-check applies. No existing test covers the F1 or F2 refusal paths; under the test-economy rule that is no finding.

## Self-check

- fix-code-correctness: reported, no findings.
- fix-code-consistency: LOW, `lymnet/farmserve/doc.go:128` keeps offered-only wording. Disputed, premise false: line 129 of the same file already says a caller that fetches the running release unoffered is sent its offer first.
- fix-proposal: LOW, the `keepRunning` doc missed F2's exit. Fixed as proposed.

## Disputed

- Self-check fork finding from fix-code-consistency, ground `premise false`: `lymnet/farmserve/doc.go:129` already covers the unoffered fetch of the running release.
  Evidence: `lymnet/farmserve/doc.go:128`, `lymnet/farmserve/doc.go:129`.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
