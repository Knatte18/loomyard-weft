---
round: 1
ledger:
    - key: import-step-test-fakes-worktree-build
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: build-key-name-declared-twice
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: dotnet-program-name-declared-twice
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: dotnet-format-command-departs-from-board-entry
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: package-doc-overstates-put-back
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: failed-put-back-leaves-partial-removal
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: mechanical
    - key: blast-radius-understated
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 is the first round. It raised seven findings, all open.

- F1 `import-step-test-fakes-worktree-build`: `TestStepRun` hand-writes `Step.Build` where the real `gatecli.BuildWorktree` can be driven.
- F2 `build-key-name-declared-twice`: `buildKey = "build"` lives in both gateslot and gatecli.
- F3 `dotnet-program-name-declared-twice`: `dotnetProgram` lives in both unusedimports and sourceformat.
- F4 `dotnet-format-command-departs-from-board-entry`: severity `hidden` and a project argument, where the entry names `info` and no project. The run's parent rules; the code stays meanwhile.
- F5 `package-doc-overstates-put-back`: an untracked, non-ignored output stays behind, against the package doc's claim.
- F6 `failed-put-back-leaves-partial-removal`: a failed put-back after a passing build leaves the removal uncommitted.
- F7 `blast-radius-understated`: the change description says `loom`, while the gate config load and `lym gate red-first` also change.
