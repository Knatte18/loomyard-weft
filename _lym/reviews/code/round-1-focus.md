---
round: 1
focus:
  - "progressDigestLines in internal/websterengine/render.go runs for every terminal batch with a Digest, whatever its status. Walk each writer of a terminal digest (record-batch, recover-batch including its dead outcomes, failBatch in batchfail.go) and settle whether a printed `none` always means the list was computed and was empty, and what the Master would then report from it."
  - "Settle whether the digest persisted in the run state holds everything a resumed summary needs for a batch that took more than one attempt (stuck or failed, then recovered), comparing what an earlier session's Master saw with what the progress lines now show."
  - "Settle whether any rendered value (a rename's reason, old or new name, a departure line, a deviation path) can contain a newline or the join separator such that the indented per-batch block becomes ambiguous or reads as another batch's status line. Check what report parsing and trailer reading guarantee."
  - "Read contracts/stencils/webster/webster-template-master.md whole as the diff leaves it, and settle whether the new instructions agree with the existing rules on what the summary is built from, what the Master may read, and which digest fields it uses. Include a batch recorded `done` before the resume versus one with another terminal status then recovered in this session, and a terminal batch that has no indented lines."
  - "The board entry asks that a resumed Master's summary can report deviations, departures and the scope guard result. Settle whether a resumed run with every batch already `done` gets all of these from the rendered prompt, including after a gate failure rewrites the summary."
  - "Check that the repository's docs describing the resume trail or the progress section (for example internal/websterengine/doc.go, and whatever PATTERN.md names for this kind of change) still hold after the format change."
  - "Check the claims in _lym/landing/summary.md and the range's commit messages, including the Root-Cause trailer and the Merge danger call, against the diff."
---

Seed focus only: no finding has been judged yet.
The change is small (the progress renderer, the Master stencil and one test table row),
so the entries aim at the states and instruction interactions that the added test row does not exercise.
