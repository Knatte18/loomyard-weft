---
round: 2
ledger:
    - key: empty-share-tier-runs-whole
      rounds:
        - 1
      status: resolved
    - key: shared-type-change-narrows
      rounds:
        - 1
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: gate-key-constants-declared-twice
      rounds:
        - 1
      status: resolved
    - key: low-risk-move-reaches-all-scope-keys
      rounds:
        - 1
      status: resolved
    - key: finalize-narrowing-ignores-high-risk
      rounds:
        - 1
      status: resolved
    - key: dotnet-tier-builds-with-no-selected-class
      rounds:
        - 1
      status: resolved
    - key: scope-all-texts-omit-risk-moves
      rounds:
        - 1
      status: resolved
    - key: reinterpretation-flags-unmoved-risk-keys
      rounds:
        - 1
      status: resolved
    - key: added-comments-name-keys-bare
      rounds:
        - 2
      status: resolved
      class: consistency
      severity: BLOCKING
      fix: mechanical
---
Round 1's findings concerned how far the landing gate's narrowing reaches, plus duplicated key-name constants, stale descriptions and over-broad reinterpretation flags.
Round 2 confirms those fixed, with two exceptions.
The shared-type rule, ruled by arbiter-r1-a69d77, is still not built: code, texts and test assertion are all absent.
The .NET tier that builds with no selected class is closed as accepted by arbiter-r1-6043ca.
Round 2 adds one new finding, bare config key names in comments the fix round wrote.
