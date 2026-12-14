---
round: 2
ledger:
    - key: cadence-immediate-meaning-change-without-reinterpretation
      rounds:
        - 1
      status: resolved
      class: design
      severity: BLOCKING
      fix: design-wrong
    - key: every-run-note-waits-under-immediate
      rounds:
        - 1
        - 2
      status: open
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: reported-intake-note-wait-cause-unfound
      rounds:
        - 1
      status: resolved
      class: design
      severity: MEDIUM
      fix: design-wrong
    - key: unreadable-intake-record-halts-triage
      rounds:
        - 1
      status: resolved
      class: design
      severity: MEDIUM
      fix: mechanical
    - key: orch-triage-role-file-contradicts-wait
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: merge-danger-door-called-two-way
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: MEDIUM
      fix: mechanical
    - key: filedbyrun-set-for-non-run-filers
      rounds:
        - 1
      status: resolved
      class: design
      severity: LOW
      fix: mechanical
    - key: beam-dobby-intake-notes-not-sent-at-conclusion
      rounds:
        - 1
      status: resolved
      class: design
      severity: LOW
      fix: design-wrong
    - key: batchmin-doc-and-readme-describe-old-wait
      rounds:
        - 1
      status: resolved
      class: consistency
      severity: LOW
      fix: mechanical
---
Round 1 raised nine findings. Round 2 closed eight of them and raised no new key.

The one still open is the breadth of the filer wait under `immediate`. Round 1 left it as a choice for the parent, and ruling `arbiter-r1-06091a` settled it on option (b): only a filer task whose run profile is `driver` holds its notes. The code and the texts still hold every run's notes. The review left unverified which source of the run profile the dobby can read cheaply on each tick.

Two round 1 resolutions rest on a stated limit. The `outsider_text` cause of the reported wait is plausible but unverified, because the note is no longer on the board. A done task's note keeps `FiledByRun`, which the review accepted.
