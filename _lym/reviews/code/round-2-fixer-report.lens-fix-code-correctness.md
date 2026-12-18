```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the changed code (the `DeliverMachine` clash condition, its message and docs, and the two test edits).

**Findings**

1. **LOW**: `internal/creelengine/machineinbound.go:100` and `doc.go`, "so a message both carriers bring is stored once". The fix removes the post-time mismatch, but the body is still compared byte for byte, and the two carriers can produce different bodies.
   - The link passes the sender's `Body` unchanged.
   - The relay passes `inboundText(body)` (`bridgein.go:280`). Its `slackLink` regexp (`inbound.go`) replaces `<http://x|label>` with `http://x` and drops the label.
   - So if Slack auto-links a scheme-less `example.com` in the posted text as `<http://example.com|example.com>`, the relay copy reads `http://example.com`. The repeat is then still refused as an id clash.
   - Whether Slack rewrites bot-posted text this way, or trims trailing whitespace or converts emoji, is **unverified**: I found no test or code here that shows it.
   - This residual predates the fix, and the review finding named only post time.

**Checked, no defect**

- **Same message through link then relay, or relay then link:** receiver, reply-to and body match, so the second gets the held id. `PeerMail.Deliver` returns no refusal, and the relay passes the message.
- **Repeated reply:** the held-message branch returns before the reply-to check, so no second wait answer and no second record.
- **Test row:** with the post-time comparison restored it failed, as the parent's red-check shows. The `PostTime` mutation is correctly dropped from the clash table, and `time` is still used.
- **Other references:** my search of `creelcli`, `slackengine`, `cmd/lym`, `docs` and `lymnet` found no other "id clash" or "post time or body" text to update. The same-hub path (`receive.go`) keeps its own post-time comparison and is unaffected.

A trade-off for the proposal lens: a sender whose ids restart and who sends identical text to the same orch within retention is now answered with the old id rather than refused.

Throwaway repositories created: none.

Tool calls (1 of 6):
- One grep and `git status`, for the body validation and other clash references, which my context did not show.
