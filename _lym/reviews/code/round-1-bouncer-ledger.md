---
round: 1
ledger:
    - key: research-preamble-not-updated-for-acted-study
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: mechanical
    - key: replay-kind-change-skips-project-removal-rule
      rounds:
        - 1
      status: open
      class: scope
      severity: MEDIUM
      fix: mechanical
    - key: replay-write-rules-narrowed-without-ruling
      rounds:
        - 1
      status: open
      class: decision
      severity: MEDIUM
      fix: design-wrong
    - key: replay-project-removal-with-members-refused
      rounds:
        - 1
      status: open
      class: design
      severity: LOW
      fix: design-wrong
    - key: slug-rule-doc-claims-stored-escaping-slug-takes-writes
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: boardserve-run-doc-implies-handlers-end-before-release
      rounds:
        - 1
      status: open
      class: consistency
      severity: LOW
      fix: mechanical
    - key: post-save-disk-render-failure-reports-failed-write
      rounds:
        - 1
      status: open
      class: decision
      severity: LOW
      fix: design-wrong
---
Round 1 is the first round; there is no prior ledger.

- `research-preamble-not-updated-for-acted-study` (F1): `docs/research/bug-hunt-fabric.md` and its index entry in `docs/research/README.md` still say nothing has acted on the study, though the diff fixes five of its filed faults. Gating under PATTERN-research-preamble. The fix text names the exact outcome wording, so it is mechanical.
- `replay-kind-change-skips-project-removal-rule` (F2): `replayRun.changeEntry` in `internal/boardengine/replay.go` lets a kind change take a project off the board with open members naming it.
- `replay-write-rules-narrowed-without-ruling` (F3): the replay runs only the slug and project removal rules and the docs were narrowed to say so; needs the parent's ruling.
- `replay-project-removal-with-members-refused` (F4): replayed removals run in parent order, so removing a project with its members in one commit is refused.
- `slug-rule-doc-claims-stored-escaping-slug-takes-writes` (F5): `internal/boardengine/doc.go:134` contradicts `checkRenders`.
- `boardserve-run-doc-implies-handlers-end-before-release` (F6): Run and Lifecycle docs in `internal/boardserve` imply handlers end before the lock release.
- `post-save-disk-render-failure-reports-failed-write` (F7): a disk render failure after the save still reports a failed write; needs the parent's ruling.
