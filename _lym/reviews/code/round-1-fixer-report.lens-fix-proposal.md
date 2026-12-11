```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review proposals the fix carried out as written (fix-proposal lens).

**1. MEDIUM: the own-session exemption for inject (F1, carried out as proposed)**
- **Changed text:** `internal/creelengine/verbs.go` `inject` (`if sender.Name != target.Name`, with the comment "A session's inject into itself carries nothing out of it"). Also the matching sentences in `creelengine/doc.go`, `PATTERN-agent-addressing.md` and the row `ATentedStrandInjectsIntoItsOwnSession`.
- **Summary:** the guard exempts every own-session inject, free text included. The only stated need is the remote-control command.
- **Case:** a session launched before `shuttle.tenting` was turned on is still running untented. lym runs worktree code from it inside tenter (`CodeRunConfinement`), so that code is in another network namespace and `senderTented` marks it tented. Its ancestry names it as that strand. `lym creel inject <own strand> "<text>"` then has `sender.Name == target.Name`, skips `refuseTentedReceiver`, and types the tented process's text into the unconfined session. The same process's `post` to that strand is refused.
- **Why the comment is wrong:** here the text does leave the tent. The sender is a confined process and the receiver is not, although both carry one strand name. I derived this case from the code and did not run it.
- **Why nothing legitimate needs the text exemption:** a really tented session's own record reads tented, so `refuseTentedReceiver` already passes it.
- **Narrower change:** exempt only command injects, `if sender.Name != target.Name || command.Name == ""`. `InjectCommand` already limits a strand to the remote-control command into its own session. The test row would then drive `InjectCommand`, and the docs would say "a strand's remote-control command into its own session".

I found no case against the other proposals carried out as written (F3, F4, F5–F10).

Outside this lens, and not introduced by the fix: `Forward` to `<shortname>:SLACK` by a tented sender passes `refuseTentedReceiver` and spends no Slack budget.

Tool calls:
- `grep` of `internal/state/state.go` `ReadJSON`: my context lacked whether a run-record read can fail transiently, which would break F3's safety claim. The read lock showed no case I could build.
