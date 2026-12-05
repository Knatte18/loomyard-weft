---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Rows (a) and (b) say \"looked up, not read\" in the loaded column, not the proposed \"yes\", since session 6's digest shows a lookup only and nothing was planted; the leaves-open items say \"may reach\". Rows (c) to (e) and the leaves-open items are as proposed."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed-differently
    reason: "The header says run.sh removes the copied login when the session ends or a terminal interrupt stops it, not \"or is stopped\": a TERM sent to run.sh alone runs the trap only after the session ends. run.sh also removes the stale digest of an earlier run."
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
---

F4 is decision-class and was left to the parent.

## Changes

Two groups, by shared files, each committed once green, with the self-check's follow-ups committed on their own.

- Report group, F1, F2, F3, F5, F9 (`45043bf1a`, `e4dab4567`), `docs/research/platform/account-dir-trial-2026-12.md`, and `_lym/landing/summary.md` for F2 and F5:
  - F1: five rows added to section 5, and the leaves-open worktree item now covers the hub root; items added for `MEMORY.md` and the session state under `projects/`.
    Marked fixed differently: the rows for `MEMORY.md` and the directories above the working directory read "looked up, not read; load not tried", not "yes".
  - F2: the brief's "What does work" sentence replaced by one that states what was tried, once, without Landlock, and that the Aim is not met in full; the same paragraph added to the change description.
  - F3: the D10 plugin bullet gained the update-at-`lym area start` sentence; a bullet added for the user-setup source.
  - F5: took the reword option, since the bundled source and the login files could not be read this round: the `mutate` claim, the login file birth times, the empty `history.jsonl` and the skill list are each said to be observed by hand and not recorded in the data.
  - F9: lines 82 and 83 replaced as proposed.
- Code group, F6, F7, F8 (`160ba38ea`, `fcbee2288`), `session/main.go` and `run.sh`:
  - F6: header comments of both files warn of the writes through the `plugins` link and the auto-updater; comments only, so measured data stays valid.
  - F7: `run.sh` has a `remove_login` function, called after the session and from a trap on `INT` and `TERM`; it removes the credentials and account files and the `backups` directories. `removeLogin` also removes `backups`.
    Marked fixed differently: the header wording, as in the frontmatter.
  - F8: `runLauncher` prints `session: no measurement; the session was killed` and returns on a killed run; `parseTrace` prints `trace: <error>` when `scanner.Err()` is set.
- No test was added or changed, so no red-check applies; both programs have no tests, and the round's check was `go build` of `session/main.go`, `sh -n` of `run.sh`, `lym loom lint-comments` and `lym loom validate-description`, all clean.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, LOW, the repeated "Leaving out `project` and `local`" sentence: fixed.
- fix-consistency, LOW, the `run.sh` header not saying a killed session writes no digest: fixed.
- fix-proposal, MEDIUM, "yes" in the loaded column for rows that rest on a lookup alone: fixed differently, as above.
- fix-proposal, LOW, a stale digest beside a killed rerun's report: fixed, `run.sh` removes the digest before a run.
- fix-proposal, LOW, the `TERM` trap running only after the session: fixed differently, by narrowing the header wording; the trap stays since an `INT` from a terminal reaches it at once.
- fix-affected-set: no findings.

All four forks returned a report.

## Disputed

None.

## Deferred

None. F4 is a `decision`-class finding the parent holds, and the report is unchanged for it.

## Rulings

None.
