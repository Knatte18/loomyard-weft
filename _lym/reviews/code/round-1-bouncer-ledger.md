---
round: 1
ledger:
    - key: template-copy-after-replay-install
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: battencli-hubtemplates-header-claims-pushed
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: beamcli-export-test-header-incomplete
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 opened three keys; there is no earlier ledger.

- `template-copy-after-replay-install` (F1): in beamcli and in two boardengine tests, hub template copies follow `boardkit.InstallReplay`, against PATTERN-test-isolation.
  The review files it as one defect in method across both packages.
  Its fix is a reordering of calls; the review leaves one point unverified, that no subtest of the two boardengine tests reads the replay before its own copy.
- `battencli-hubtemplates-header-claims-pushed` (F2): the file header says every pair is pushed, but `beamOnlyHub` adds one with `SkipPush`.
- `beamcli-export-test-header-incomplete` (F3): the header omits the `BeamHub` and `TaskHub` exports.
