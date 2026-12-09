---
round: 2
focus:
  - "Wherever the diff says a merge-in task for a beam only behind its parent lands as a fast-forward (internal/beamcli/doc.go, internal/beamcli/mergeparent.go, the Long help in internal/beamcli/cli.go, _lym/landing/summary.md, the commit messages), check the claim against the landing code the diff leaves: internal/landingshed/finalize.go passes NoFastForward: true for the single landing, and internal/fabricengine/landingchain.go writes a new commit under TrueMerge for the queue landing. Settle whether any claim still says more than the landing does, or whether the diff now builds the fast-forward and keeps it inside Finalize under the parent lock."
---

The focus names the one question left open from round 1, the landing claim, and leaves the rest of the range to ordinary review.
