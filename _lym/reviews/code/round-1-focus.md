---
round: 1
focus:
  - "internal/creelengine/tenting.go senderTented: with the HubTenting branch gone for strand senders, does a strand sender with no readable pane, or a pane found with a nil Tenting seam, still resolve correctly (tented when unreadable, untented otherwise)? Is the removed warn log for an unreadable switch still needed anywhere?"
  - "internal/creelengine/server.go placementChecked: a strand sender judged untented is now placement-checked while tenting is on or unreadable. Settle whether this closes the rename-own-strand route without wrongly checking or refusing the unconfined orch, and whether the doc comment matches the code."
  - "tentedReceiverWayForward and refuseTentedInject in tenting.go: check every call site (outbound.go, machineinbound.go, verbs.go, server.go) passes the right shortname, sender and receiver, and that the isText parameter removal left no caller or test stale. Is an inject of a command into an orch now pointed at a post that cannot carry a command?"
  - "tenting_test.go: do the changed and new tests still assert what their names say, in particular that the orch of a tenting hub posts untented, and do they cover the cross-hub and cross-machine way-forward wording for an orch receiver, the sender's own hub orch, and a non-orch receiver?"
  - "PATTERN-agent-addressing.md, doc.go and the Tenting interface comments against the code: do they agree on when a sender is tented, and are the declared PATTERN changes landed with the tests named in its Held-by line?"
  - "docs/research edits and commit messages: do they describe the change accurately against the decision record's goal (judge the sender by its own launch record, name a working way forward)?"
---

The decision record has only a Goal section, so the answer key is the goal text.
