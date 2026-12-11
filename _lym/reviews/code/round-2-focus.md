---
round: 2
focus:
  - "internal/creelengine/journal.go writeLine and journalWriter: after a failed write whose Truncate also fails, does any later append still write after the torn bytes, or does the writer refuse every later write so that openJournal's repairTail cuts the tail on the next start? Does the writeLine doc comment match the behaviour?"
  - "internal/creelengine/journal.go rotate: when writing the high-water record to a new day file fails, does a later append run rotate again and write the high-water record that doc.go promises every day file opens with?"
  - "docs/research/bug-hunt-sessions.md preamble and its entry in docs/research/README.md: do both name the faults this diff fixes (creel-cross-hub-reply-sender, creel-journal-torn-mid-file, creel-machine-dedup-loses-mail) while the study stays open, as PATTERN-research-preamble requires?"
  - "internal/creelengine/receive.go Deliver, the check that a cross-hub reply's sender matches sent.To: is the case where the receiving hub forwarded the message to another strand, which then replies as the holder, either handled or stated as refused in the Deliver doc comment and in doc.go's cross-hub reply line, with a crosshub_test.go row covering it?"
  - "internal/creelengine/machineinbound.go id clash refusal: does its text name a step the sender can take, given that the relay (slackengine/bridgein.go) skips a refused message for good, and does it render the retention from the constant instead of a literal?"
---

These are the sites round 1 left open; each entry restates its question in full.
