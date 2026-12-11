```yaml
lens: bound-breaker
outcome: reported
```

Bound-breaker lens: I attacked every bound, guard and claim about existing code in the record.

**Claims attacked**
- D1 Bound, "Anthropic messages API with its own account's token alone": **broken**. URL-sourced content blocks get past `deny_body` (F3).
- D1 Bound, "the hub's own GitHub repositories": **broken**. The repository is public, so this is an unbudgeted publication channel (F2).
- D1, no loopback, LAN or metadata reach: held (`local_tcp: deny`, and tenter vets every address).
- D1/D6, events file forgeable from a tent: held. tenter README:125 refuses a write grant over the events file.
- D2, tenter refuses a declared placeholder with no value: held (tenter README:182).
- D2, code run takes the inherited `CLAUDE_CONFIG_DIR`: **broken**. A tented caller picks the account (F9).
- D4, "Landlock cannot exclude a file inside a read grant": held.
- D4, the refusal's way forward clears it: **broken** when a file sits at both places (F5).
- D4, moving the directory is safe across lym versions: **broken**. The Slack socket lock, presence and peers files move too (F6).
- D4 against PATTERN-tent-exits, "no lym credential readable in a tent": **broken** by D4's own Bound on the area token files (F11).
- D5 Bound, "a code run reaches GitHub only as an untrusted host": **broken**. The routes are open to any tented process (F4).
- D7 Bound, "tented strands send Slack at most the key's bytes a day": **broken** by a forged program claim (F1).
- D7, cross-machine posts are counted: held.
- D8, "Mail from lym's own programs is outside the rule": **broken**. A program claim is forgeable (F1), and LOOM mail relays an instruction (F7).
- D8, the receiver's way forward "turn tenting on for the receiver's worktree": **broken**. The switch is set only in the hub's default layer (F8).
- D8, the sender judged by network namespace: held in principle, but unpinned and silent on failure (F10).
- D8, a tented strand inside a PID namespace is resolved to its pane: held. SO_PEERCRED gives the host-view pid, and ancestry stays inside the pane tree.
- A tented session turns its own worktree's switch off so code runs untented: held. `CategoryConfinement` refuses the key in a local layer (`internal/configengine/layers.go:93-95,411-416`).
- D6, the dedup rule against retried offsets: held. Each destination keeps its own offset.
- D6, agent text in alerts: **broken**, minor (F12).

**Findings**

F1 — BLOCKING, design, D7 and D8 (decision-record.md:211, :239)
- The program exemption is forgeable by the tented orch and by tented code runs.
- `resolveSender` makes a process in an orch pane that claims a program a `ProgramSender` (`internal/creelengine/identity.go:60-89`).
- It does the same for a process in no pane, such as a tented code run the dobby starts (identity.go:95-97).
- The claim is "set only through the Go client API", but a tented program can speak the socket protocol itself (identity.go:42).
- Counterexample: the tented orch signs as `<shortname>:X` and posts to `<shortname>:SLACK`. `slackRelayCheck` skips program senders (slackpost.go:43), D7 counts nothing, and D8 exempts it.
- The fix judges the program exemption by the peer's network namespace or pane, never by the claim.

F2 — BLOCKING, design, D1 Bound and D9 Bound (decision-record.md:80-85, :110-111, :258)
- The hub's repository is public. `gh repo view Knatte18/loomyard --json visibility` answers PUBLIC.
- The `github` route allows `git-receive-pack`, and `github-api` allows pull-request calls and issue comments, all unbudgeted.
- So a tented program can push any local bytes to a branch, or post them as a PR body or comment, and publish them in bulk. That includes unpushed work, Bolt records, and anything else the tent reads.
- The Bound says "the hub's own repositories" without stating this. D9's "no issue creation" does not close the comment and PR-body channel.

F3 — BLOCKING, design, D1 `deny_body` (decision-record.md:78)
- The deny list covers `mcp_servers` and `tools[].type=web_fetch*` only.
- Messages API image and document blocks with `source.type: url` make Anthropic's servers fetch a URL the program chooses. Data can ride in that URL, many blocks per request, unbudgeted.
- Evidence: the D1 text. The `url` source type is from the Messages API reference, which I did not fetch, so this needs a pin.
- The Bound's "web_fetch and MCP refused, since either sends to a URL of the program's choosing" misses this route.

F4 — MEDIUM, design, D5 Bound (decision-record.md:181-183)
- "Such a call ... reaches GitHub only as an untrusted host within the budgets" is false.
- Any tented process, unmarked code runs included, can call `http://127.0.0.1:<port>/github-api/...` or `/github/...` directly. The proxy injects the operator's token regardless of the `LYM_TENTED` mark (tenter README:451-467; trusted routes are on the program's `lo`).

F5 — MEDIUM, design, D4 refusal (decision-record.md:151-152, :159-165)
- Counterexample:
  1. The current lym migrates the token cache to the new place.
  2. An older lym on another hub refreshes the 12-hour cache (`cacheFreshness`, `internal/githubclient/cache.go:21`) and rewrites `credentials.json` at the old place (cache.go:105-158).
  3. The next check's migration finds a file already at the new place, so "leaving a file already at the new place as it is" leaves the old file where it is.
  4. The check refuses. Its way forward, "deploy the current lym to every hub", never removes the stale old-place file.
- The way forward has to name removing or merging the old file, or migration has to replace or delete it.

F6 — MEDIUM, design, D4 move (decision-record.md:148-152)
- `githubclient.CredentialDir` also names the Slack socket lock, presence and peers files (`internal/hubgeom/slackgeom.go:24-32`).
- The record moves the directory but migrates only two files.
- Under mixed lym versions, the old and new relays take different socket locks, which allows two Socket Mode holders and split presence and peers records. The record is silent on this.

F7 — MEDIUM, design, D8 Bound (decision-record.md:243-245)
- "creel is the one channel this closes" leaves out program-relayed instructions.
- A tented orch's `lym loom decision add` makes `<shortname>:LOOM` mail the run's agent, which acts on it "as on a message from ly:orch" (`internal/loomcli/decision.go:465`, and the agent prompt's LOOM rule). D8 exempts program mail.
- So a tented orch instructs an untented-by-launch run through LOOM. The Bound names only board and Bolt files.

F8 — MEDIUM, design, D8 receiver rule and way forward (decision-record.md:231-233, :241-242)
- `shuttle.tenting` is `CategoryConfinement`: "Only the hub's default layer sets it, so no worktree turns its own confinement off or on" (`internal/configengine/layers.go:93-95`; `internal/shuttleengine/config.go:153`).
- "Turn tenting on for the receiver's worktree" is not possible, and "its worktree has `shuttle.tenting` on" is a hub fact.
- Within a hub, a tented-to-untented case arises only from a last-launch mismatch: no tenter on PATH, or a launch from before the switch turned on. The way forward should be relaunching under tenter.
- Q8, Q14 and the Rejected alternative ("receiver judged by the switch") rest on the same premise.

F9 — MEDIUM, design, D2 code run (decision-record.md:128-129)
- The account is "read from the `CLAUDE_CONFIG_DIR` it inherits". The tented agent controls that variable for any `lym` verb it runs.
- So a code run's start can be pinned to a directory the agent writes, holding a `.credentials.json` for an account another person reads.
- tenter README:504 states that a trusted route then sends local files in bulk, unbudgeted, to such an account.
- The record gives no bound on which directories qualify, for example only accounts in lym's account registry.

F10 — MEDIUM, design, D8 sender by network namespace (decision-record.md:228-230)
- tenter always clones `CLONE_NEWNET` (`cli/namespace_linux.go:30`), so the premise holds when the namespaces layer is enforced.
- Reading `/proc/<pid>/ns/net` is a ptrace-read access check. It holds for the same-uid owner of the child user namespace, but nothing pins it.
- The record does not say what happens when the read fails or the peer is reaped (`readPeer` reports `reaped`, peer_linux.go:24-55): whether the sender then counts as tented or untented.

F11 — MEDIUM, consistency, D4 Bound against the declared PATTERN-tent-exits (decision-record.md:166, :340)
- D4 leaves the closed area's `area-token-*` GitHub token files in the per-user config directory, which every tent reads (support-log.md:383; `internal/githubclient/areatoken.go:11-19`).
- That contradicts the declared PATTERN text "no lym credential readable in a tent".

F12 — LOW, design, D6 line content (decision-record.md:192-194)
- The alert line carries the event's `host`, a name the tented program chose.
- It reaches the orch and Slack as a program post, outside D7's budget.
- The channel is small: one line per budget and host a day, under `new_hosts` and the host and session budgets.

**Tool calls**
1. `creelengine/identity.go` `resolveSender` and `checkProgramClaim`, `githubclient/areatoken.go`, and the loom decision-mail constant: the manifest listed only identity.go's function names, not the program-claim logic.
2. `configengine` local-layer paths: to test whether a tented session can write its worktree's switch.
3. Where `TentingKey` is defined and how it is categorised, plus `tentingNow`: the manifest lacked the switch's layer rules.
4. `configengine`'s `CategoryConfinement` definition: to confirm that only the hub's default layer may set the switch.
5. No fifth call; four calls were used.

I created no throwaway repository.
