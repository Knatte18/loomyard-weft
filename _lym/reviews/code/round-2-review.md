---
verdict: APPROVED
findings:
  - id: F1
    carries: F4
    severity: MEDIUM
    class: consistency
    location: internal/creelengine/machineinbound.go:94
    summary: "The code keeps the machine path's old reply guard as the arbiter's ruling accepts, but the change description's Mail across machines bullet (_lym/landing/summary.md, Design decisions) was not rewritten as the ruling directs: it still gives the reason the ruling strikes, that a forwardee that is no orch cannot reply across machines in any case, and never says that a forwarded-to orch's reply is still refused by the asking machine, nor that the Slack relay's envelope carries no holder field."
    fix: "Leave machineinbound.go and crossmachine.go unchanged; the ruling accepts the gap. In _lym/landing/summary.md, replace the Design decisions bullet that opens 'Mail across machines keeps the old check.' with one stating: mail across machines keeps the old check, so a reply from an orch the message was forwarded to (forward.go lets machine mail go to any strand, and requireOrchSender admits any orch) is still refused by the asking machine, because the Slack relay's envelope carries no holder field. Drop the clause 'a forwardee that is no orch cannot reply across machines in any case'. Also add one bullet under What changes saying the machine reply guard's refusal now names the asking orch by its machine address in its way forward, which commit b132004 changed and the description omits."
prior:
  - id: F1
    status: resolved
    answer: ReplyWith (verbs.go:370-374) sets DeliveredTo only when original.DeliveredTo differs from the replier, and the field's comments in receive.go, fold.go, journal.go, verbs.go and doc.go now say only a forwardee's reply sets it.
  - id: F2
    status: resolved
    answer: Deliver runs its reply guard (receive.go:166-170) before confirmWithSender (receive.go:182), so an older asking daemon refuses a forwardee's reply in its guard, and every other reply carries no delivered_to and confirms against the empty outbound field; the bullet now says exactly that.
  - id: F3
    status: resolved
    answer: The Merge danger door reads one-way and the blast radius creel.
  - id: F4
    status: open
    answer: The arbiter's ruling accepts the machine-path gap and asks only for the change description's bullet to be rewritten; the bullet still carries the struck reason and omits the orch forwardee, so it is carried as F1.
  - id: F5
    status: resolved
    answer: The Deliver doc now says the sending hub's confirm checks the holder, and that a sending hub not knowing the field leaves only its rule that the replier holds the message to bound it; ReplyWith's Holder check (verbs.go:351) makes that rule hold.
  - id: F6
    status: resolved
    answer: The refusal's way forward now names mail.Receiver, the asking strand.
---

### [MEDIUM] Change description's machine-path bullet does not follow the arbiter's ruling

**Location:** `internal/creelengine/machineinbound.go:94`; the text to fix is the Mail across machines bullet in `_lym/landing/summary.md`.

**Issue:** The ruling `arbiter-r1-1d10bf` keeps the machine reply guard (`sent.To != mail.Sender`) and `replyAcrossMachinesLocked` unchanged, and the code does keep them.
It also tells the fixer to rewrite the bullet.
The new bullet must say that a forwarded-to orch's reply is still refused, give the Slack relay's envelope, which has no holder field, as the reason, and drop the old reason.
The bullet still reads: Only an orch posts to another machine, the Slack relay carries no holder field, and a forwardee that is no orch cannot reply across machines in any case.
It still gives the old reason and never names the refused orch forwardee.
Separately, commit `b132004` changed the machine guard's refusal so its way forward names the asking orch by machine address, and the description's What changes section does not mention it.

## Notes

- Mixed binaries, cross-hub: I traced both directions.
  If the replying hub is upgraded and the asking hub is old, a forwardee's reply is refused in the old reply guard before any confirm, and every other reply carries no `delivered_to`, so it confirms against an empty `outboundEntry.DeliveredTo`.
  If the replying hub is old and the asking hub is upgraded, the reply carries no field, the asking hub falls back to `mail.Sender`, and the old check applies.
- Neither machine-path change is a new finding.
  The guard condition the ruling names is unchanged, and changing the refusal's way forward is a non-BLOCKING change on a changed hunk, so this incremental round cannot raise it.
- `lym gate test ./internal/creelengine` passed at tier0: 537 passed, 1 skipped, 0 failed.
