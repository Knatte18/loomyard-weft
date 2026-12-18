---
round: 3
ledger:
    - key: study-preamble-updated-only-in-last-part
      rounds:
        - 1
        - 2
      status: resolved
    - key: second-clone-registration-has-no-sharer
      rounds:
        - 1
      status: resolved
    - key: second-board-cannot-reach-amended-tip
      rounds:
        - 1
      status: resolved
    - key: measurement-run-may-be-carried-no-no-carry
      rounds:
        - 1
        - 2
      status: resolved
    - key: catch-up-adds-other-savings-to-measured-fall
      rounds:
        - 1
      status: resolved
    - key: target-miss-allowance-unbounded
      rounds:
        - 1
        - 2
        - 3
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: push-refspec-fact-unpinned
      rounds:
        - 1
      status: resolved
    - key: one-repo-mark-slot-key-claim
      rounds:
        - 1
      status: resolved
    - key: fabricengine-builder-call-site-rationale
      rounds:
        - 1
      status: resolved
    - key: part-filer-wording-and-fourth-part-reason
      rounds:
        - 1
      status: resolved
    - key: part4-overwrites-git-lookup-outcome
      rounds:
        - 3
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: criteria-compare-single-run-figures
      rounds:
        - 3
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
---
## Round 1

Ten findings on study upkeep, second-clone hubs, the measurement rule and smaller points.

## Round 2

Three design findings. Seven round-1 keys were resolved.

## Round 3

Study upkeep and the measurement-run rule are now resolved. Two new BLOCKING design findings appeared.

- **Study outcome:** part 4 would rewrite the study's outcome and replace the item that `git-lookups-in-process` wrote.
- **Criteria:** the D2 and D7 criteria compare single-run figures that vary between runs of the same tree.
- **Missed target:** the census step counts more git than the hubs still built per test. This is LOW and carried.
