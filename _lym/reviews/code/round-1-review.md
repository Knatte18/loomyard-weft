---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/creelengine/verbs.go:372
    summary: Every cross-hub reply now carries a non-empty DeliveredTo, and Confirm compares it, so an asking daemon on an older binary, which decodes HubMail without the field and confirms without it, drops every reply from an upgraded hub, the asked strand's own reply included, and the refusal returns the reply unretried.
    fix: "In ReplyWith's cross-hub branch (verbs.go:370-373), set the outbound record's DeliveredTo only when original.DeliveredTo differs from sender.Name, leaving it empty otherwise; so a reply from the strand the message was delivered to carries no field and confirms on an older hub as before, and only a forwardee's reply carries it. Deliver's cmp.Or(mail.DeliveredTo, mail.Sender) fallback and Confirm's equality need no change. Update the comments that describe the field to say it is set only on a forwardee's reply: receive.go:57-58 (HubMail.DeliveredTo), fold.go:153 (outboundEntry.DeliveredTo), journal.go:154 (record.DeliveredTo), verbs.go:332 (ReplyWith doc) and doc.go:410-411."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: _lym/landing/summary.md
    summary: "The Design decisions bullet claims an asking daemon built before the change ignores the field and refuses a forwardee's reply as before; as the code stands, that daemon's confirm omits the field, the upgraded hub's Confirm answers no, and every reply from the upgraded hub is dropped."
    fix: "After F1's change, keep the claim but make it exact: an asking daemon built before the change refuses a forwardee's reply in its reply guard as before, and gets the old tuple for every other reply, since only a forwardee's reply carries delivered_to. If F1 is not applied, replace the claim with the true effect: such a daemon drops every reply from an upgraded hub until it restarts on the new binary."
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: The Merge danger door is two-way, yet the diff adds a field to the HubMail wire format that another hub's daemon, possibly on another binary, reads, and to the journal's outbound records.
    fix: "In the change description's ## Merge danger section, change the **Door:** line to one-way, leaving the **Blast radius:** line at creel."
  - id: F4
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/creelengine/machineinbound.go:94
    summary: "The goal says the machine path has the same limit; the diff leaves the machine-inbound reply check (sent.To != mail.Sender) and replyAcrossMachinesLocked unchanged, the commit message is silent on it, and the change description's reason misses an orch forwardee: forward.go:33-39 lets machine mail go to any strand of the hub and requireOrchSender admits any orch, so a forwarded-to orch's reply is refused."
    fix: "Two choices for the run's parent: build the machine path too, carrying the delivered-to strand on the machine-outbound reply record, through the Slack relay's envelope, and checking it in machineinbound.go's reply guard; or accept the gap as out of scope. If the gap is accepted, correct the change description's Mail across machines bullet to name the orch forwardee that stays refused, and add a sentence to the commit message stating the machine path keeps the old check and why."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/creelengine/receive.go:132
    summary: The Deliver doc says the sending hub's confirm vouches that the message was delivered to the holder, but a sending hub on an older binary drops the unknown field and confirms without checking it.
    fix: "Replace receive.go:132's clause with one that holds for both binaries, e.g. the sending hub's confirm checks that holder against its journal, and a sending hub too old to know the field leaves only its own reply rule, that the sender holds the message, to bound it."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/creelengine/receive.go:166
    summary: "The refusal's first half names the holder, but its way forward tells the reader, who is the replying strand that gets the returned-message notice, to post anew to mail.Sender, which is that replier itself; the asker is mail.Receiver."
    fix: "In receive.go:166, pass mail.Receiver instead of mail.Sender as the last Sprintf argument, so the way forward reads lym creel post <the asking strand>. The stranger row at crosshub_test.go:354 asserts only the never sent to part and still holds."
---

The diff carries DeliveredTo through the reply's journal record, the fold, the retention carry and the outbound worker.
Deliver checks it with a fallback to the sender, and the replying hub's Confirm covers it.
Every goal point but the machine path is built, the F2 reversal reads the same across doc.go, the Deliver, ReplyWith and field comments, and the tests pin acceptance of the forwardee and the Confirm tuple.
No PATTERN entry is violated and the directive declares no PATTERN changes.
`lym board get` answered `json payload required`, so the record's Goal stands as the board entry.

### [MEDIUM] Mixed-binary hubs drop every cross-hub reply

**Location:** internal/creelengine/verbs.go:372

**Issue:** `applyInbound` folds `DeliveredTo` as `cmp.Or(rec.DeliveredTo, rec.To)` (fold.go:564), so `ReplyWith` journals it non-empty on every reply.
An older asking daemon decodes the deliver with plain `json.Unmarshal` (server.go:275), dropping `delivered_to`, and `confirmWithSender` resends the decoded mail (receive.go:273-275).
The upgraded hub's `Confirm` compares `"alpha"` with `""` and answers no; the older hub journals a drop, and the worker takes the refusal as an answer and returns the reply.
The window lasts until the old daemon's binary-replaced poll fires, or for as long as two hubs run different lym binaries.

### [MEDIUM] Change description's older-daemon claim is false

**Location:** _lym/landing/summary.md

**Issue:** The Design decisions section says an older asking daemon refuses only a forwardee's reply; the code makes it drop every reply, per F1.

### [MEDIUM] Merge danger door called two-way for a wire-format change

**Location:** _lym/landing/summary.md

**Issue:** The rubric makes a two-way call a finding when the diff changes a format another binary reads; `HubMail` gains `delivered_to`, read by other hubs' daemons, and the journal's outbound records gain it too.

### [MEDIUM] Machine path left out without a ruling

**Location:** internal/creelengine/machineinbound.go:94

**Issue:** The goal states the machine path has the same limit; the diff does not touch it, and the change description's reason, that a forwardee that is no orch cannot reply, leaves out a forwardee that is an orch.
Building it touches the Slack relay's envelope, so whether it is in scope is the parent's call.

### [LOW] Deliver doc overstates what the confirm vouches for

**Location:** internal/creelengine/receive.go:132

**Issue:** The claim holds only when the replying hub runs the new binary.

### [LOW] Refusal's way forward names the replier itself

**Location:** internal/creelengine/receive.go:166

**Issue:** The way forward predates the diff, but the diff rewrote this line, and now its two halves name different strands; machineinbound.go:94 carries the same pre-existing wording.

## Rejected

- heldLocked's duplicate match ignores HubMail.DeliveredTo: a retry of one outbound always carries the same journaled value, and a deliver differing only in it answers accepted with the held id and stores nothing, so no state goes wrong.
- A forged DeliveredTo confirmed by an older replying hub: the old ReplyWith holder check means the sender held the message, and Deliver accepts only a DeliveredTo equal to sent.To, so the forge admits nothing beyond a genuine holder's reply; F5 covers the doc's overstatement.
- Missing test rows for a DeliveredTo the asker never sent to and for the empty-field fallback: the stranger row pins the fallback and the refusal, the Confirm mutation row pins the field's check, and test economy asks for no more.
