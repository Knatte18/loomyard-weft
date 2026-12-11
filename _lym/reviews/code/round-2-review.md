---
verdict: APPROVED
prior:
  - id: F1
    status: resolved
    answer: Both the preamble outcome of docs/research/bug-hunt-sessions.md and its docs/research/README.md entry now open with `open;` and name the three fixed faults, with status kept at open. The names are the study's own table rows (bug-hunt-sessions.md lines 48, 54 and 57), so they are no tooling names.
  - id: F2
    status: open
  - id: F3
    status: resolved
    answer: writeLine sets w.failed when the Truncate fails and returns it before any encode, stat or write. rotate returns w.failed before closing or opening a day file, so neither append nor RollDay (pool.go:167) opens a newer file behind the torn tail. The writeLine doc comment says a failed cut stops every later write, and doc.go says the same of writes and day rolls. The fixer's reason for also guarding rotate holds.
  - id: F4
    status: resolved
    answer: When the high-water write fails, rotate clears w.day and closes the file. The next append's day comparison then calls rotate again, which reopens the still-empty file and writes the high-water record. Once a cut has failed, w.failed refuses that call instead.
  - id: F5
    status: resolved
    answer: The refusal now ends with a way forward and renders the retention as int(MachineInboundRetention/(24*time.Hour)). It names the highest sending id held from that sender, which fits a relay that skips a refused message with a channel notice (slackengine/bridgein.go:358-361) that quotes the reason.
findings:
  - id: F1
    carries: F2
    severity: MEDIUM
    class: scope
    location: internal/creelengine/receive.go:310
    summary: The arbiter ruling arbiter-r1-213ce0 asks for doc text and a forwarding test row that are still missing. Neither the Deliver doc comment nor doc.go's cross-hub reply line (doc.go:410) says that a reply from a strand the receiving hub forwarded the message to is refused, and the new crosshub_test.go row delivers from an unrelated strand rather than forwarding the inbound message first.
    fix: "In internal/creelengine/receive.go, after the Deliver doc comment line `A reply is refused unless it names a message this hub sent from its receiver to its sender.`, add the line `A reply from a strand the receiving hub forwarded the message to is refused, so that strand answers by posting anew.` In internal/creelengine/doc.go, add the same sentence after line 410, which carries the same rule. In internal/creelengine/crosshub_test.go TestDaemon_CrossHubDeliver, add a row that runs the forward end to end. Start both daemons, then post from a strand of p.receiving to alpha on p.sending with a wait for a reply, and let it deliver. On p.sending, forward the inbound message from alpha to a second strand of that hub with a VerbForward request through p.client(p.sending), the way the row at crosshub_test.go:428-430 forwards. Reply from that second strand, which ReplyWith (verbs.go:365-378) journals as an outbound reply whose From is the second strand. Assert that p.receiving stores no inbound reply and that its wait does not resolve with that text. Unverified: whether the p.sending rig lists a second live strand that may hold the forwarded message, and the request verb that the reply goes through in a hubPair test. The fixer reads hubPair and the rig setup at the top of crosshub_test.go to settle both."
---

### [MEDIUM] The ruled doc text and forwarding test row for the sent.To check are still missing

**Location:** internal/creelengine/receive.go:310

**Issue:** The decision record's ruling arbiter-r1-213ce0 keeps the sent.To check but asks for three things:
the Deliver doc comment and doc.go's cross-hub reply line must say that a reply from a strand the receiving hub forwarded the message to is refused, and that the strand answers by posting anew;
and a crosshub_test.go row must forward the inbound message and pin the refusal.
No commit in this round touches receive.go or crosshub_test.go.
The only doc text is the generic rule `A reply is refused unless it names a message this hub sent from its receiver to its sender.`, from commit 8e004b99d.
It never names the forward case or the way forward that the ruling asks to state.
The row `AReplyFromAStrandTheAnsweredMessageWasNotSentToIsRefusedAndTheAskedStrandsReplyIsAccepted` delivers a synthetic HubMail from `ly:beta:driver`, a strand that never held the message.
So the path the ruling names goes untested.
On that path, ReplyWith requires the replier to hold the message (verbs.go:350), so only the forwardee can reply after a forward, and it journals the reply with its own name as From (verbs.go:371).
The previous round marked this finding as ruled in scope by the parent, so it is carried with class `scope` for the fixer.

## Focus departures

- "internal/creelengine/receive.go Deliver, the check that a cross-hub reply's sender matches sent.To: ... with a crosshub_test.go row covering it?"
  I settled this from the code alone and did not run the crosshub tests.
  The diff has no row that forwards the message, so nothing could pin the forward case.
  I ran no gate here, since a burler reviewer's write surface is the review file alone and the verify gate owns test results.
