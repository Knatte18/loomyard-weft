---
round: 1
focus:
  - "Scope against the board entry, ask records: the change description says `bad309726` (#373) already exempts the guard's `_lym/kept/asks` paths. Read that exemption in the code at HEAD and settle whether it covers every path and change kind the entry's halts name, including a checkout whose `_lym` sits under a subdirectory, and the report's later \"changed\", \"added\" and \"restored since the last check\" wordings across resumes."
  - "Scope against the board entry, the window: the entry asks that the judge window close when the judge session ends, so a resume does not reopen it. Trace `changeTime`, `recordGuardHalt` and every caller through the halt and resume sequences (session returned or not, clean or dirty re-check, repeated resumes, a crash before any halt, a halt followed by a partly restored tree) and settle which sequences can still date a write made while the run sat halted, or after the judge ended, as inside the judge's window."
  - "Correctness of `CheckedAt`: settle where `recordGuardHalt` is reached with `returned` false and no changes, whether a judge process can still be writing at that time, whether the early return over uncommitted records or a failed records write leaves the window or the mark wrong, how the extra records commit interacts with the guard's own snapshot and baseline digest, and whether any path that rewrites or replaces the judge-session mark drops or wrongly carries `checked_at`."
  - "Record format and merge danger: `SessionMark` gains `checked_at`. Check how the scope record is decoded, including by a binary built before this change, and judge the change description's door and blast radius against that."
  - "Root cause and claims: check the `Root-Cause:` trailer and the change description's account of the incident (the grown window, which modification times fell after which halt, what the new wording says for them) against the code before and after the diff."
  - "Test and docs: settle whether `AResumedRunsWindowStartsAtTheCheckThatFoundNothing` would fail if the window start or the persisted `CheckedAt` broke, given its fake clock, and whether `doc.go`, the field comment, the function comments and any spec or doc describing the guard's window or the judge-session mark agree with the code."
---

Seed pass: nothing has been reviewed yet.
The decision record holds only its `## Goal` entry, with no `Added after Discussion` entry, so the entry is the measuring stick.
