---
round: 1
entries:
  - key: plugin-tree-install-condition-never-settles
    status: closed
    finding: F1
    reason: "No fix commit exists, checked in the uncommitted decision-record.md: D1 defines the canonical-listing plugin hash computed over the cache version directory, D6 leaves an uninstalled plugin out and skips a step whose target already matches, and the lymrelease tier 0 criterion covers the skipped and once-mirrored trees"
  - key: prechange-start-script-swaps-farm
    status: closed
    finding: F2
    reason: "No fix commit exists, checked in the uncommitted decision-record.md: D5 names the pre-change start script path (renderFarmStartProgram), the root-cause constraint names it as the third swap path, and the migration constraint moves every paired machine to this build before Neve's first signed deploy"
  - key: build-id-offer-misses-partial-install
    status: closed
    finding: F3
    reason: "No fix commit exists, checked in the uncommitted decision-record.md: D4 has each listener report its verified release serial and the farm offer to every listener lacking it, replacing the build-id test with D6 deciding writes, and the broad tier 1 criterion adds the matching-lymfarm, differing-lym receiver"
---
