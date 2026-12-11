---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "Setting CLAUDE_CONFIG_DIR to account_dir for every account would set it to ~/.claude for the default account, which moves Claude Code's .claude.json (internal/shuttleengine/claudeengine/accountenv.go:46-48). D2 sets it for a numbered account and for every account in a closed area, and unsets it for the default account outside one, as launch lines do. The registry check judges the account, not its directory, so a closed area's claude-<n> directories pass (claudeengine/doc.go:247-249)."
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed-differently
    reason: "The observed namespace read was not pinned as a Constraint. Observing it needs a process started under tenter, which only a tier1 test in the repository may do, and tests are outside this round's write surface. The record names the read as an unobserved Auto-mode assumption, which a new tier1 acceptance test pins. The fail-closed rule was added as proposed, limited to Linux and treating a sender in no pane as judged by namespace alone, since off Linux creel reads identity from the environment (internal/creelengine/identity.go:65-66)."
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed-differently
    reason: "Naming LOOM's decision mail as a remaining channel would contradict D8 once F4 is applied: lym loom decision add posts from the calling verb's process (internal/loomcli/decision.go:378), so from a tented orch pane it is a tented program sender and is refused to an untented run. D8's Bound states that refusal and names program relays from outside every tent as the remaining channel."
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed
  - id: F15
    disposition: fixed
  - id: F16
    disposition: fixed
---

# Round 1 fixer report

## Changes

All changes are in `_lym/discussion/decision-record.md` and `_lym/discussion/support-log.md`.

- F1: the `github` route allows only `info/refs` and `git-upload-pack`.
  `github-api` allows `GET /user` and repository `GET` reads, and no write.
  D1 now says that a tented process starts no pusher (`internal/runpusher/start.go`).
  It also adds that a marked `lym loom land` refuses before its push and pull-request writes,
  and a marked `lym board intake` before its comment-and-close, each naming a host shell as the way forward.
  D1's Bound names the public repository and the lack of a budget on trusted routes.
  D9's Bound says the route allows no write at all.
  An Open risk records that whether land or intake runs tented today is unread.
- F2: `deny_body` refuses a URL source at four nestings of image and document blocks.
  Two Constraints pin the facts behind this:
  the Messages API schema (https://platform.claude.com/docs/en/api/messages, fetched this round),
  and tenter's selector grammar (`internal/proxy/guard.go`, `parseBodySelector`, `matchesElements` at v0.2.0).
  The D1 tier0 test now covers a URL-sourced image block and a URL-sourced document block in a tool result.
- F3: D4 moves only the token files.
  The socket lock, presence and peers stay where `hubgeom.SlackMachine` puts them, and D4 names `internal/slackcli/hook.go`.
- F4: D7 and D8 judge a program or EXTERNAL sender by its peer process: its namespace, or its pane's tented launch.
  The D7 and D8 tests have rows named as guarding the Goal.
- F5: D2 takes a code run's account from the session's run record and checks it against the account registry.
  The registry refusal names `lym claude account register <n>` as the way forward.
  CLAUDE_CONFIG_DIR inside tenter is set or unset as a launch line does it, as the disposition above explains.
  Q4 is revised to match, and the D2 test has the matching rows.
- F6: area token files move with D4's token files and fall under the launch check.
  The Scope Out bullet is removed.
  An Open risk covers areaengine's grant.
  Q12 and Q5 are revised to match.
- F7: D8 judges a receiver by its last launch alone.
  The record covers `RevivalWrap` revivals and the orch, through `orchengine.State.RunDir`.
  The way forward is now a relaunch under tenter, with the switch turned on if it is off.
  The posted-back refusal across hubs carries the same way forward.
  Q8, Q13 and Q14 are revised, along with the rejected alternative.
- F8: D2 lists revivals.
  `RevivalWrap` takes the run directory from its caller, and an Open risk records how each caller finds it.
- F9: see the disposition. The record gains an Auto-mode assumption and a tier1 creelengine test row.
- F10: migration moves a token file the new place lacks.
  It replaces the new-place file with a newer old-place one and removes an older old-place one.
  The D4 Bound is updated, and the D4 githubclient test has the rows.
- F11: D5's Bound is rewritten as proposed.
- F12: see the disposition.
- F13: a post to a hub program is outside the receiver rule, and D7 bounds posts to SLACK. D8's test has a tented-to-program row.
- F14: each test bullet names its tier.
  A Review bullet covers `pattern/PATTERN-tent-exits.md`, and the matching note is dropped.
- F15: the rejected alternative now rejects judging the receiver by namespace.
- F16: D6 cuts the host to 253 bytes and states a Bound. The D6 test has the row.
- The support log gains a Round 1 entry, and Turn 5's two superseded bullets point to round 1.

No test was added or changed: the target is a decision record, so the red-check does not apply.

## Self-check

Self-check judgements, one per fork finding:

- fix-consistency, MEDIUM, closed-area bullet stale after dropping push: fixed (fetch loses nothing; push goes through the pusher outside the tent).
- fix-consistency, MEDIUM, D7 lacked D8's EXTERNAL extension: fixed (D7 and its test row cover EXTERNAL).
- fix-consistency, LOW, token-scope setup step asked for writes: fixed (read-only).
- fix-consistency, LOW, Q3 and Q5 stale: fixed.
- fix-consistency, LOW, Scope bullet named strands only: fixed (tented sender).
- fix-consistency, LOW, Turn 5 bullets contradict round 1: fixed (pointers added).
- fix-claims, MEDIUM, `GET /user` login read outside repository paths: fixed (route allows `GET /user`).
- fix-way-forward, MEDIUM, `RevivalWrap` has no run record: fixed (run directory from its caller; Open risk on how callers find it).
- fix-way-forward, MEDIUM, land and intake had no way forward: fixed (marked verbs refuse first, naming a host shell).
- fix-way-forward, LOW, registry refusal had no way forward: fixed (`lym claude account register <n>`).
- fix-way-forward, LOW, relaunch way forward fails while the switch is off: fixed (turn the switch on, then relaunch; same way forward across hubs).
- fix-proposal, BLOCKING, CLAUDE_CONFIG_DIR on the default account moves `.claude.json`: fixed (unset for the default account outside a closed area).
- fix-proposal, MEDIUM, registry check refuses closed-area account directories: fixed (judged by account, not directory).
- fix-proposal, BLOCKING, fail-closed rule refuses everything off Linux and counts no-pane programs: fixed (Linux only; a no-pane sender is judged by namespace alone; test row for a no-pane program).
- fix-proposal, MEDIUM, LOOM mail from a tented pane contradicts the Bound: fixed (Bound states the refusal; test row added).

Every fork returned a report.

## Disputed

None.

## Deferred

None.

## Rulings

None.
