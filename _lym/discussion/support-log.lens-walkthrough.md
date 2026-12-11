```yaml
lens: walkthrough
outcome: reported
```

Walkthrough lens: I ran each decision's mechanism end to end on one concrete case and checked the end state against the decision's own stated purpose.

**Findings**

1. **MEDIUM — D2, default account.**
   - Summary: D2 takes `account_dir` from "the one lym sets as `CLAUDE_CONFIG_DIR` on its launch line". For the default account lym unsets that variable, so the step gets nothing and D2's refusal rule refuses every default-account launch.
   - Evidence: the launch subagent reported that `accountenv.go` "sets or unsets `CLAUDE_CONFIG_DIR` on every launch".
   - Case: a session on the default account `~/.claude`. The value D2 reads is unset, and the "no account to name" refusal fires.
   - Fix: name the account config directory itself, `~/.claude` included, not the variable.

2. **MEDIUM — D4, order of migration and the check.**
   - Summary: the move happens only when a lym process outside a tent resolves githubclient's credential directory. A session launch need not resolve it, but the launch check refuses any credential file left at the old place.
   - Case: the first tented launch after landing, with `~/.config/lym/credentials.json` present and the policy granting `~/.config/lym` for reading. Nothing has moved the file, the read check finds it, and the launch is refused.
   - The fix the refusal names, "grant no path that covers it", contradicts D4's own rationale that a policy must grant that directory.
   - Fix: state that the launch check and the code-run check migrate first, then probe.

3. **MEDIUM — D4, area token files.**
   - Summary: D4 moves the area token files `area-token-<hub key>`, but a closed area reads its own token (`areatoken.go`) through grants `areaengine` builds for the old path. The record does not say whether those grants follow the move.
   - Case: a hub in a closed area, whose token file sits at the old place. Area sessions carry no `tenting.InsideEnv`, so a lym process in the area counts as "outside a tent" and tries the move. The area's Landlock domain may refuse the write, or the area's grants may no longer cover the new path.
   - Fix: either leave the area token files out of D4, or route the move through `areaengine`'s grants.

4. **MEDIUM — D1 and D5, the intake agent.**
   - Summary: the `github-api` route allows "only the reads and pull-request calls `internal/pullrequest` makes". The intake agent's issue calls run inside its tent through githubclient, so D5 sends them to that route, which refuses them. Under tenting, the intake agent can no longer close issues or list them.
   - Evidence: `internal/boardcli/intake.go` and `intakestart.go` call `internal/hubissues`, whose `Repo.CommentAndClose` makes an issue comment and an issue close.
   - Case: an intake agent closing issue N runs `lym board intake …` in its tent. D5 sends the call to the `LYM_GITHUB_API_URL` base, and the route answers 403.
   - Fix: widen the allow list to the issue reads, comments and closes on the hub's own repositories. The issue create, which `selfreport` needs, stays excluded.

5. **MEDIUM — D8, the cross-hub refusal reaching the sender.**
   - Summary: D8 says "the sender gets a refusal naming the receiver", but a cross-hub post is accepted into the sending daemon's outbound journal and delivered later. The receiving side refuses only at its confirm, after `lym creel post` has already returned success, so nothing carries the refusal back.
   - Evidence: the channels subagent reported that "the delivery is an outbound journal record, sent by the daemon outside the tent" (`creelengine/crosshub.go`).
   - Fix: either the sending daemon learns the receiver's tenting before it accepts the post, or the record says the cross-hub refusal is a journalled drop that the sender never sees.

6. **MEDIUM — D8, a tented orch and an untented run.**
   - Summary: D8 refuses replies too. A tented orch therefore cannot answer an `--expect-reply` question from an agent of a worktree whose tenting is off.
   - Case: a beam with tenting off asks its parent, the tented prime orch. The orch's `lym creel post --reply` is refused, and the run waits.
   - The record's Bound names no such cost and offers no way forward beyond turning tenting on for that worktree.

7. **LOW — D6, duplicate orch lines.**
   - Summary: the offset advances only after both sends succeed. When the orch notice succeeds and the Slack send fails, the next read sends the same orch line again, every 10 seconds while Slack stays down.
   - Fix: keep one offset per destination.

**Each decision, the case used, and the outcome**

| Decision | Case | Purpose |
| --- | --- | --- |
| D1 | git fetch of `https://github.com/O/R.git` inside a tent, routed through the `github` route | Met |
| D1 | the `github-api` route for the intake agent | Not met (finding 4) |
| D2 | a session on account 2 | Met |
| D2 | a session on the default account | Not met (finding 1) |
| D2 | a gate run from a session | Met |
| D3 | a tented Claude launch | Met |
| D4 | the first launch after landing | Not met (finding 2) |
| D4 | an area hub | At risk (finding 3) |
| D5 | `lym beam pr` inside a tent | Met |
| D5 | the intake agent | Not met (finding 4) |
| D6 | an enforce `session_bytes` event | Met; duplicates while Slack fails (finding 7) |
| D7 | a tented orch's turn-end replies | Met |
| D8 | same hub, tented to untented | Met for the block; the orch's reply case is a cost (finding 6) |
| D8 | across hubs | The sender's refusal does not follow (finding 5) |
| D9 | `selfreport` with `tenting.InsideEnv` set | Met |
| D10 | the note | Met |

The D1 fetch case holds because:
- tenter sets `NO_PROXY` to the loopback names, so git reaches the route directly.
- The route strips the `github` prefix, and the allow patterns match.
- The `Authorization` credential header is legal on a route without `authorization_tokens`; tenter's `trusted.go` checks it.
- The pusher outside the tent is unaffected, because the `GIT_CONFIG_*` variables are set only inside the tent.
- `RemoteURL` reads the origin through go-git and applies no `insteadOf` (`internal/gitrepo/remote.go`), so `pullrequest` still parses `github.com` owner/repo inside a tent.

**Tool calls**

- grep of tenter's `internal/grants/trusted.go` for the Authorization rules: my context did not settle whether `credential.header: Authorization` is legal.
- grep of `internal/gitrepo/remote.go` for `RemoteURL`: I needed to know whether reading the origin applies the policy's `insteadOf`.
- grep for the callers of `hubissues` and `CommentAndClose`: I needed to know which in-tent verbs make GitHub issue calls that the D1 route allow list omits.
