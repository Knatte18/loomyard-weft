---
round: 1
focus:
  - "Scope against the answer key: the Goal leaves open whether the area should read its hub-wide grants from _tenter/ in Bolt while keeping machine-specific values local. The diff answers no with docs alone and no areaengine change. Settle whether that answers the Goal's question, and whether a choice this size belongs in the record's empty Decisions section (or as a departure in the commit) rather than only in docs prose."
  - "docs/area-contract.md new paragraph: check each factual claim against the code and the other docs. Does a process inside the area really write the whole hub, the Bolt checkout included? Does a changed agents' policy in _tenter/ really go through an approval step, and does the area have none? Is `lym config area` the real host-shell verb, and does running it on each machine set the same grants?"
  - "pattern/PATTERN-config-layers.md added line: check that it agrees with the area-contract paragraph and with the other places that describe what lives in _tenter/ (docs/overview.md, docs/tenter-network.md, the rest of PATTERN-config-layers.md). Does any of them still say or imply that hub-wide area config moves into _tenter/?"
  - "Wording criteria and stencil wording in both added passages: one claim per line, the repository's terms (hub key, Bolt checkout, agents' policy), no hedging, and no reasoning that depends on a run or finding name (F8, tenter-config-dir-in-bolt) the docs do not otherwise define."
  - "Commit message: does it describe the change accurately (docs only, no behaviour change), and does it record that this choice closes the open question the Goal raised?"
---

The diff touches only two docs: a 6-line paragraph in docs/area-contract.md and one line in
pattern/PATTERN-config-layers.md, under a single commit. Nothing changes in the code. The review
turns on three questions. Does a documented "no" settle the Goal's open question? Are the security
claims behind that "no" true of the code? Do the other docs describing _tenter/ still agree?
