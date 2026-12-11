---
round: 2
ledger:
  - key: build-rows-without-format-step
    rounds: [1]
    status: resolved
  - key: format-failure-leaves-dirty-tree
    rounds: [1]
    status: resolved
  - key: skip-notes-not-in-row-output
    rounds: [1]
    status: resolved
  - key: testdata-go-fixtures-rewritten
    rounds: [1]
    status: resolved
  - key: finalize-ignores-format-carry
    rounds: [1, 2]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: gofmt-removal-trailer-unmeasured
    rounds: [1, 2]
    status: open
    class: decision
    severity: MEDIUM
    fix: mechanical
  - key: overview-fmt-refusal-wording
    rounds: [1]
    status: resolved
  - key: loomshed-doc-omits-withformatstep
    rounds: [1]
    status: resolved
  - key: ruff-windows-venv-path
    rounds: [1]
    status: resolved
  - key: blast-radius-too-narrow
    rounds: [1]
    status: resolved
---
Round 1 opened ten findings. Round 2 resolved eight of them:

- the format step on build rows that approve at once (F1)
- the tree put back on each failure path of `Step.Run` (F2)
- skip notes posted to the parent (F3)
- testdata Go fixtures skipped (F4)
- the overview wording (F7), the loomshed doc (F8), the Windows ruff path (F9) and the blast radius line (F10)

Two keys stay open:

- finalize-ignores-format-carry (round 2 F11, design MEDIUM): ruling arbiter-r1-bc9b1c says to keep `RanOnTree` from the copied entry in `formattedCarries`, so Finalize's exact-tree lookup takes a carried pass. The code, its doc comments, the test and the change description still have the old behaviour. The ruling has already fixed the design, so the remaining edit is local and its result is spelled out: `mechanical`.
- gofmt-removal-trailer-unmeasured (round 2 F12, decision MEDIUM): ruling arbiter-r1-fb5b4b keeps the removal and its trailer as they are. The parent closes this key by recording the ruling as an added decision-record entry, and the target needs no change.
