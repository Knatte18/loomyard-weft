# Accept a cross-machine reply from the orch a message was forwarded to

`creel-cross-hub-followup-1d10bf` · Task · enhancement, creel · starting · Worktree-Create

Depends on: [`tent-creel-dobby`](design-tent-creel-dobby.md)

Mail across machines still accepts a reply only from the orch the asking machine sent the message to (machineinbound.go's reply guard compares sent.To with mail.Sender). When the receiving hub forwards machine mail to another orch, that orch's reply is refused, so the asker's wait never ends with the answer. Closing this needs the delivered-to strand carried on the machine-outbound reply record (replyAcrossMachinesLocked), through the Slack relay's envelope, and checked in the machine-inbound reply guard, like HubMail.DeliveredTo on the hub path. The run that built the hub path left this out because it needs a new field on the relay envelope.

The arbiter of run creel-cross-hub-followup-213ce0 left this work outside the run when it ruled finding F4 of round 1 at Code-Bouncer: Accept the machine-path gap. machineinbound.go's reply guard (sent.To != mail.Sender) and replyAcrossMachinesLocked stay unchanged in this run. The fixer rewrites the Mail across machines bullet in the change description to say that the machine path keeps the old check, so a reply from a forwardee that is an orch (forward.go lets machine mail be forwarded to any strand, and requireOrchSender admits any orch) is still refused by the asking machine. The bullet also says why: the Slack relay's envelope carries no holder field. The old reason, that a forwardee that is no orch cannot reply across machines in any case, comes out.
