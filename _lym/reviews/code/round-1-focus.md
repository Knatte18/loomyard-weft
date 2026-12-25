---
round: 1
focus:
  - "Changed sentences under `pattern/` and `docs/`: check each new statement against the code on this branch, not against the claim line that reported it. Is it true, and complete where it reads as exhaustive (allowlists, exemptions, callers, scan roots, error cases)?"
  - "Rule text in the `pattern/` diff: did any edit change a rule's force or reach (who is bound, what is banned or exempt) rather than only its description of the code? Look closely at config-layers, test-isolation, test-speed, gate-slot, pair-remote, fabric-boundary, refusal-way-forward and shed-driver."
  - "Rules the change description names as broken by the code: does the text there stand unchanged, is each named break real, and is every such case among the claims either named or accounted for? Compare the claim list with the diff and the description."
  - "Claims with no edit in the diff: is each one rightly skipped under the goal's `How` section? This includes the `docs/design/gui/spec.md` group, where any sentence saying how the code is today was in scope."
  - "Edits that add or keep a list of files, callers or line numbers: does the goal's preference for cutting it or pointing to where to look it up apply, and do the added words stay as few as fit?"
  - "`docs/logging-inventory.md` deletion: does any reference to it remain, and is the `internal/lymcwd/enforcement_test.go` row removal the only non-doc change, with the test's check otherwise unweakened?"
  - "Commit messages and `_lym/landing/summary.md`: do the counts and statements of what was corrected, left alone and why agree with the claim list and the diff, including the statement that every claim describes a real difference?"
---

Seed focus for a docs-only change. The main risk is a correction that trusts the reported claim instead of the code, or that shifts what a rule requires.