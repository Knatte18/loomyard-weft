---
round: 2
ledger:
    - key: archive-tag-deletion-breaks-pair-remote-rule
      rounds:
        - 1
      status: resolved
    - key: reports-lose-runs-past-tag-retention
      rounds:
        - 1
        - 2
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: tag-age-read-from-commit-date
      rounds:
        - 1
        - 2
      status: open
      class: decision
      severity: LOW
      fix: design-wrong
    - key: summary-missing-after-compaction-figures
      rounds:
        - 1
        - 2
      status: open
      class: decision
      severity: LOW
      fix: mechanical
    - key: pruning-gc-starved-by-shared-stamp
      rounds:
        - 1
      status: resolved
    - key: idle-full-gc-untested
      rounds:
        - 1
      status: resolved
    - key: blast-radius-understated
      rounds:
        - 1
      status: resolved
    - key: remove-doc-comment-stale-gc
      rounds:
        - 1
      status: resolved
    - key: retention-days-overflow
      rounds:
        - 1
      status: resolved
    - key: origin-tag-read-no-deadline
      rounds:
        - 1
      status: resolved
    - key: compaction-rules-in-engine
      rounds:
        - 2
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
---
Round 1 raised the deletion of local archive tags (its clash with the pair-remote rule, its effect on run reports, how a tag's age is read) and the daily compaction (a shared stamp starving the pruning gc, no test of the full gc).
Round 2 resolves the pair-remote clash, the stamp split, the idle full-gc test, the blast radius, Remove's doc comment, the retention clamp and the origin read deadline.

Open now:
the compaction-kind and stamp-time rule still lives in `fabricengine`'s `housekeepStores` rather than `fabriccore` (BLOCKING, PATTERN-fabric-core);
the report run-unit doc sentence the F2 ruling asks for is missing from `internal/reportengine/doc.go` (LOW);
tag dating by commit time and the absent after figures are held for the parent, each already accepted by a ruling in the decision record (LOW `decision`).
