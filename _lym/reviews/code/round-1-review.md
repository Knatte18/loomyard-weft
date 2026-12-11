---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: scope
    origin: lens:code-affected-set
    location: docs/research/bug-hunt-sessions.md:3
    summary: The diff fixes three faults the bug-hunt-sessions study filed but leaves its preamble and index entry saying nothing has acted on it, against PATTERN-research-preamble.
    fix: "In docs/research/bug-hunt-sessions.md, keep `status: open` and replace the preamble's outcome text with one naming the three fixed faults, such as `open; creel-cross-hub-reply-sender, creel-journal-torn-mid-file and creel-machine-dedup-loses-mail are fixed, and the other filed faults are not yet acted on.` In docs/research/README.md, replace the bug-hunt-sessions entry's `Outcome: open; nothing has yet acted on the study.` line (line 65) with the same text, opening with `open;` as the index requires for an open study. Follow the bug-hunt-fabric entry's form. Leave the rest of the report as it is, and name no tooling (no board, task or run) in the text."
  - id: F2
    severity: MEDIUM
    class: decision
    origin: lens:code-correctness
    location: internal/creelengine/receive.go:157
    summary: The new sent.To check refuses a legitimate reply to a cross-hub message the receiving hub forwarded, since only the forwardee holds it and may reply, and its name differs from sent.To.
    fix: "The board entry prescribes this exact check, so this needs the run's parent. Choose one. (a) Accept the gap: keep the check, and state in the Deliver doc comment and the doc.go cross-hub reply line that a reply from a strand the message was forwarded to is refused, so its answer arrives only as plain mail. (b) Build what is missing: the asking hub cannot see a forward on the other hub, because HubMail carries no field naming the strand the answered message was delivered to. The replying hub's ReplyWith (verbs.go:365-378) and the deliver request would have to carry the answered message's DeliveredTo, and Deliver would compare sent.To with it while the replying hub vouches for the holder. Either choice adds a crosshub_test.go row that forwards the inbound message before the reply."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/creelengine/journal.go:316
    summary: When the Truncate after a failed write also fails, writeLine returns the joined error but the writer keeps appending after the partial bytes, which brings back the torn mid-file line.
    fix: "Add a field to journalWriter, such as `failed error`, set in writeLine when the Truncate fails, to the joined error. At the top of writeLine, return that error, naming the day file and saying that a restart repairs the tail, before any encode or write. Every later append then refuses, so the torn bytes stay the newest file's last line, which openJournal's repairTail cuts on the next start. Add a sentence to the writeLine doc comment saying that a failed cut stops every later write. The existing writeFault seam cannot make Truncate fail, so this needs no new test unless the fixer adds a seam for the cut."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/creelengine/journal.go:365
    summary: When rotate's high-water write fails, the cut leaves the new day file empty while w.day already names it, so later appends skip rotate, the file never gets its high-water record and retention skips that day, against the doc.go line 93 claim.
    fix: "In rotate, when writeLine of the high-water record returns an error, call w.close() and set w.day to the empty string before returning the error, so the next append runs rotate again. The reopened file is still empty, so it writes the high-water record and runs retain."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/creelengine/machineinbound.go:78
    summary: The id clash refusal states no step the sender can take, because the relay skips a refused message for good, and it hard-codes the seven-day retention that journalRetention holds.
    fix: "Reword the error to end with a way forward that fits the relay, which skips a refused message with a notice and never redelivers it (slackengine/bridgein.go:357-361), such as `; way forward: the sender posts the text anew, which gives it a new sending id`. Render the retention from the constant, for example as `int(MachineInboundRetention/(24*time.Hour))` days, in place of the literal \"seven-day\". Leave receive.go:254, which the diff does not change."
---

### [BLOCKING] The study the diff acts on still says nothing acted on it

**Location:** `docs/research/bug-hunt-sessions.md:3`

**Issue:** `docs/research/bug-hunt-sessions.md` filed `creel-cross-hub-reply-sender`, `creel-journal-torn-mid-file` and `creel-machine-dedup-loses-mail` (table rows at lines 47, 53 and 56), and this diff fixes all three.
The preamble still reads `outcome: open; nothing has yet acted on the study.`, and so does the index entry at `docs/research/README.md:64-65`.
`PATTERN-research-preamble` requires a change that acts on a study to update the report's preamble and index entry in the same change.
The `bug-hunt-fabric` entry shows the form for a partly acted-on study: it stays `open` and names what is fixed.

### [MEDIUM] A reply from a forwardee is now refused

**Location:** `internal/creelengine/receive.go:157`

**Issue:** `forward.go:33-40` lets a strand forward a message from another hub to another strand of its own hub, and the fold then sets `Holder` to that strand (`fold.go:424-427`).
`ReplyWith` lets only the holder reply (`verbs.go:350`) and sends the reply `From: sender.Name` (`verbs.go:371`).
So after a forward, the forwardee is the only strand that can answer, and the asking hub refuses its reply because `sent.To` still names the first receiver.
The asking hub's wait never resolves with the answer.
The board entry asks for exactly `sent.To != mail.Sender`, so the choice between accepting this and building a way to vouch for the forward belongs to the parent.

### [MEDIUM] A failed cut leaves the writer appending after torn bytes

**Location:** `internal/creelengine/journal.go:316`

**Issue:** `writeLine` joins the `Truncate` error into its return, but `journalWriter` keeps the same file and offset.
The next `append` writes right after the partial bytes, which makes the merged mid-file line that stops the daemon from starting, the same fault the change removes.
If the writer refused every later append, the torn bytes would stay the last line, and `repairTail` would cut them on the next start.

### [LOW] A failed high-water write leaves the day file without its high-water record

**Location:** `internal/creelengine/journal.go:365`

**Issue:** `rotate` sets `w.file, w.day` before it writes the high-water record.
When that write fails, the cut now leaves an empty file, and the next `append` sees `day == w.day` and skips `rotate`.
The day file then never opens with the high-water record that `doc.go:93` promises, and `retain` waits for the next day change.
The skipped `rotate` predates the diff, but the diff's cut is what leaves the file empty instead of torn.
No id is reused, because older files are not deleted before a later day file gets its own high-water record.

### [LOW] The id clash refusal offers no way forward that fits its reader

**Location:** `internal/creelengine/machineinbound.go:78`

**Issue:** The text says a delivery succeeds once the sender's ids pass the clashing id or the held message leaves retention.
The relay reads a creel refusal through `IsDaemonRefusal`, posts a notice and moves past the message for good (`internal/slackengine/bridgein.go:357-361`), so this message is never delivered later.
The step that delivers its text is a fresh post from the sender, which the text does not name.
The text also writes the retention as "seven-day", while `journalRetention` (`journal.go:79`) holds the value.

## Rejected

- No test of the clash check's receiver field and no sync-failure case (handler): each field compared is part of one behaviour the clash row already pins, and the cut on a failed write is the same branch for a short write and a failed sync. The rubric makes a missing test for a single case no finding.
- Scope gaps (code-scope lens): none raised. Each hunk traces to one of the board entry's three goal points or is an edit one of them forces.
- The hard-coded retention as a separate PATTERN-code-conventions violation (code-affected-set F4): that entry covers names and paths that can go stale, not a duration in a message. The stale literal is merged into F5 at LOW.
