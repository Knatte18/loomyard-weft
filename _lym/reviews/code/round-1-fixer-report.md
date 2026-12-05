---
dispositions:
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
---

# Fixer report, round 1

## Changes

- **F2, F3, F8** (commit `31064017e`):
  - F2: the commit carries the `Root-Cause:` trailer naming the defect. `2f68a6f28` is not rewritten.
  - F3: `startCreelForAreaRelay` (`internal/slackcli/wiring.go`) now takes the forwarding file's path and starts the daemon only while some orch's button is on.
    The check sits in that function, after the inside-area test, so a process outside an area reads nothing extra.
    The fact the review left unverified: `slackengine.ReadForwarding` returns the sorted names of the orchs whose button is on, and an error.
  - F8: the package doc names `start`, `away` and switching a slack button on, and the button condition.
- **F5** (commit `68ff9aca9`): the doc comments of `Client.Reach` and `StartHubDaemon` promise an accepted connection and claim no answer from the daemon.
- **F7, F9** (commit `565f4fe80`): `TestArea` quotes the gate command's script path with escaped double quotes, and the credential-helper line has its space back.
- **F6** (`_lym/landing/summary.md`, not committed): both subtest counts of 27 are gone.
  The before figure of 11 failing subtests, which the review left unverified, is kept as the author's and was not re-measured, since that needs a run of an earlier commit.
  For F3, the product-fault section now names the slack button's switch-on and the button condition.
  `lym loom validate-description` passes.

## Verification

- `lym gate test ./internal/slackcli`: tier0 passed.
- `lym gate test --tier 2 --host local ./internal/areacli -- -run '^TestArea$' -v`: `TestArea` and every subtest passed, none skipped.
  The same run on the farm host skipped, since that kernel answers Landlock ABI 3.
- `go build ./internal/creelengine ./internal/creelcli` passed.
- `lym loom lint-comments` passed before each commit.
- No test was added and no assertion changed, so no red-check applied.
  No test pins that an in-area `away` with no button on leaves the daemon unstarted.

## Self-check

No fork returned a finding.

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

## Deferred

## Rulings
