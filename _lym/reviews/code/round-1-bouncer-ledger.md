---
round: 1
ledger:
  - key: land-pull-halts-on-standing-merge-record
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: design-wrong
  - key: warp-head-stale-after-second-upstream-read
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: push-record-gap-reads-as-rewind
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: tiplanded-way-forward-misses-unlanded-commit
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: landpull-test-rows-drive-one-path
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: pull-texts-omit-rewound-exception
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1, the first round: the reviewer approved the diff with no blocking finding.
The diff makes a branch that holds all of origin's commits end the code side of a pull with nothing moved.

What stays open:

- F1: a standing merge record from another landing still ends the Land row's prime pull as Stuck.
  The reviewer found this by reading and did not reproduce it.
- F2 and F3: two narrow read-order gaps in `readWarpAhead`.
- F4: the spent-bound message of `TipLanded` names a command that does not push a commit no landing made.
- F5 and F6: a duplicate test row, and two texts that leave out the rewound case.
