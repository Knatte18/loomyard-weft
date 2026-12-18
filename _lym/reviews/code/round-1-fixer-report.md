---
dispositions:
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "The proposed text drops all advice to run the command again. A transient failure of the namespaces probe could give the same refusal (raised by the self-check, not reproduced), so the way forward now reads 'make the machine enforce the layer as before, then run the same command again; '."
---

## Changes

- F2: removed the two sentences on retrying a replaced binary from `pattern/PATTERN-tent-git-writes.md`.
  A second commit restores a line break the first one lost.
- F3: removed `TestHostGitStartRefusal` and the `errors` import from `internal/tenting/hostgit_test.go`,
  with a `Loosened-Check` trailer.
- F4 (fixed differently): changed the way forward in `HostGitStartRefusal` in `internal/tenting/hostgit.go`.
  The proposed wording without any rerun advice was not used, for the reason in the frontmatter.
  A second commit restores the space after the semicolon that the first one lost.

No test was added or had its assertions changed, so no red check applied.
The last gate on each changed package and the guard tests passed.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, BLOCKING (lost space in the F4 message): fixed.
- fix-proposal, MEDIUM (the same lost space): fixed, merged with the finding above.
- fix-proposal, LOW (no rerun advice for a transient probe failure): fixed differently;
  the rerun follows the machine repair instead of opening the way forward.

## Disputed

## Deferred

## Handed to the parent

## Rulings
