# Accept a cross-hub reply from the strand a message was forwarded to

`creel-cross-hub-followup-213ce0` · Task · enhancement, creel · running · Code-Burler-Review

A cross-hub reply is now accepted only from the strand the asking hub sent the message to (sent.To). When the receiving hub forwards that message to another of its strands, only the forwardee holds it and may reply, and the asking hub refuses that reply, so its wait never resolves with the answer. Closing the gap needs the reply to carry the strand the answered message was delivered to (HubMail has no such field; ReplyWith in verbs.go and the deliver request would carry DeliveredTo), and Deliver to compare sent.To with it while the replying hub vouches for the holder. The machine path has the same limit. This was left out because it adds a wire field and a trust rule beyond the one-line sender check the fix asked for.

The arbiter of run creel-cross-hub-reply-sender left this work outside the run when it ruled finding F2 of round 1 at Code-Bouncer: Keep the sent.To check the board entry prescribes; state in the Deliver doc comment and doc.go's cross-hub reply line that a reply from a strand the receiving hub forwarded the message to is refused, so that strand answers by posting anew, and add a crosshub_test.go row that forwards the inbound message and pins the refusal.
