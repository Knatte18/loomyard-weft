```yaml
lens: fix-code-consistency
outcome: reported
```

Task: fix-code-consistency lens over the F1 change set (Deliver doc line, doc.go line, new forwarding row in `crosshub_test.go`).

Findings whose set I left unchecked: none. F1's set is the sites that state the cross-hub reply rule. I reran that search, and it covers `receive.go`, `doc.go`, `forward.go`, `internal/creelcli/cli.go` and `verbs_test.go`.

1. LOW. Changed text: the new sentence in `internal/creelengine/receive.go` (Deliver doc) and `internal/creelengine/doc.go:411`, "A reply from a strand the receiving hub forwarded the message to is refused, so that strand answers by posting anew."
   Summary: the forward side, where the forwarder and the forwardee read about this, was not updated to match.
   Evidence: the `lym creel forward` help at `internal/creelcli/cli.go:591-592` says only "A message from another hub or machine is forwarded only to a strand of this hub; to reach another hub's strand, post anew with lym creel post." The `Forward` doc comment in `internal/creelengine/forward.go` says the same. Neither tells the forwardee that its `post --reply` will come back as a refused return and not reach the asker. In the new row the reply is journaled as outbound and returns only later, through `outbound-returned` and a CREEL notice. Adding one sentence to the forward help or the Forward doc would close it.

2. LOW. Changed text: the same sentence, added for cross-hub mail only.
   Summary: the cross-machine twin of the rule has the same forward behaviour and no matching doc line.
   Evidence: `internal/creelengine/machineinbound.go:93` refuses a machine reply when `sent.To != mail.Sender`. The machine-mail reply path therefore refuses a forwardee's reply in the same way, and `forward.go` forwards machine mail to strands of this hub too. The ruling named only the cross-hub path, so this is a twin left as it was, not a gap in the ruling.

No throwaway repositories created.

Tool calls:
- grep across the worktree for the rule's wording ("names a message this hub sent", "forwarded the message to", "forwarded only to a strand"): my context lacked the full set of sites that state the rule.
- grep in `internal/creelcli/cli.go` for the cross-hub reply and forward lines: my context did not hold the CLI help.
- sed of `cli.go` lines 365-395 and 580-600: to read the post and forward help text in full.
