---
round: 1
focus:
  - "D5 and D1: the forced command `lym peer link <peer>`, the `authorized_keys` line written for an own-user peer, and the revoke gap on a farm-user machine. Does each state what it can skip or let through, and what bounds it? Check the claim that `restrict` plus the forced command grants no shell, pty or forward: is it stated with a pin, or only asserted?"
  - "D3: the carry-over rule that Septim's existing pairing counts as acceptance under D4 until the operator approves anew. This downgrades the both-sides-approval guard. Is its bound stated, and does the Goal's claim that a hub sends code only after the operator named the peer still hold for it?"
  - "D6: tool and kernel facts the design rests on (unprivileged tmpfs mount in a user namespace, tmpfs over the home directory, Landlock ABI 9 absent on OSL46, tenter not enforcing). Each should give the observed result and where it is pinned. Separately, the Open risks line that unprivileged user namespaces on OSL46 are unchecked: is it a fact left for later that research could settle, or is the start probe a real bound?"
  - "Open risks and Auto-mode assumptions: is the D5 link-ruling question one only the parent can settle (`decision`), or a choice the writer can make? Do the Auto-mode assumptions restate Decisions word for word, so they belong nowhere else?"
  - "Acceptance criteria: does each criterion name the behavior and tier of its test, and ask for broad tests rather than one per case or refusal (D1/D3/D4, D7 rows, D5)? Does D6's criterion show that the test reaches own-user mode on a kernel that lacks the features it depends on?"
  - "Relocation: decision-record.md prose that is deliberation and not a requirement (Rationale paragraphs, D1's glossary wording, D8 history). Check that any requirement in it is extracted first, since Plan-Write never reads support-log.md."
---

Seed focus for round 1. The record is large and its risk sits in the new link, isolation and carry-over edges, so the entries aim there.
No entry asks about a missing rejected alternative, a missing plan-writer notes section, call-site enumeration, or a single-case test.
