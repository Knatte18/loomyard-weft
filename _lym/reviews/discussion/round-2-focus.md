---
round: 2
exclude_lenses: []
focus:
  - "Added flow steps (D3, D4, D5 and their acceptance criteria in _lym/discussion/decision-record.md): for each step, can it observe what it asserts on the existing seams, and what state does it leave for later steps on the same hub? Include the ahead or diverged parent, given that Finalize.Call runs mergeUnlocked before landUnderLock and parentMergeTip in internal/landingshed/parentmerge.go picks the upstream tip; process-wide state such as the run-mail dropper shared by parallel tier2 flows; and any checkout or reconcile step against an unreachable records origin."
  - "Deletions with no replacement (D2 to D8): which refusal or rule guarding risk W, G, P or U has no surviving test once every part has landed? Count a test as surviving only if D3 to D8 keep it. Sites to check: cancelUnderWay and registeredBattenAlive as read by internal/pairteardown/skip.go; checkout and reconcile with an unreachable origin in internal/fabricengine and internal/fabriccore; the D7 rules whose only other callers are internal/fabriccli or internal/fabricengine tests that D5 trims or deletes."
  - "Git-call figures (D12 and the Figures today table): does each prescribed command read the row of the tree being judged, for both the before and the after figure? Check against runReport in internal/gatecli/report.go, its slug and since filters and the row's measured time, with parts running side by side."
  - "Part boundaries (D11 against D1, D3, D9, D10 and acceptance criteria 2 and 3): can each part L1 to L5, T1, T2 and the others be done as written, with every narrow row it replaces, every D9 removal and every edit outside its package assigned to it, including ratchet entries in cmd/lym/filelength_test.go? Does any kept table fail a criterion or contradict D2?"
---

All four lenses that ran carry a finding at MEDIUM, so none is excluded.
The entries follow the areas the round's fixes are likely to rewrite.
