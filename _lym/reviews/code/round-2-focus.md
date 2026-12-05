---
round: 2
focus:
  - "internal/fabriccli/reconcile_missingbolt_integration_test.go, the OldLayout row's rewritten-tag block: settle whether origin's rewritten tag commits exist only in origin, not in the records store, so the fetch inside tagsOriginLacksByTree runs, and whether the row asserts the store's refs/heads and refs/remotes read the same before and after the reset call."
  - "internal/runprofile/reinterpret.go, ReinterpretFlatProfiles and flatProfile: settle how a per-recipe profile that mixes recipe mapping blocks with a null or scalar module block is treated, whether its valid blocks survive and the profile is flagged with the editor way forward, and whether TestReinterpretFlatProfiles covers that shape."
  - "internal/fabriccli/fabric.go, runReconcile: settle whether the comment above the RefuseHubWithoutBolt call names both a hub a killed clone left and a hub of the old layout."
---

Focus targets the sites of the committed diff that round 1 found open.
