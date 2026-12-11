```yaml
lens: interactions
outcome: reported
```

Interactions lens, run over the pairs of decisions in `decision-record.md`: 13 pairs hold, 6 have breaks, and acceptance coverage has gaps for D8 and D6.

**Pairs checked**
- D1 × D5 (`LYM_GITHUB_API_URL` is set in `env.set` and kept by the `LYM_*` prefix): held.
- D1 × D3 (the policy omits the telemetry variable and lym sets it on the launch line): held for sessions, broken for Claude started inside a code run (F5).
- D1 × D4 (route credential files stay outside every grant, and the read check covers lym's credential directory and gh's `hosts.yml`): held.
- D1 × D6 (D6 reads the events path the starting section gives): broken when two hubs copy the section unchanged (F1).
- D1 × D2 (the declared `account_dir` with no default, against the D2 refusal): held. A start with no account blocks every gate run, which is accepted as a bound.
- D2 × D3 (both write the launch line; `CLAUDE_CONFIG_DIR` survives into a nested code run): held.
- D2 × D4 (the read check runs on code runs, while `.credentials.json` stays readable by design): held.
- D4 × D5 (inside a tent nothing reads either the old or the new credential place): held.
- D4 × the existing closed-area area token files: broken (F2).
- D4 × the Slack relay reading `slack.json`: broken during a binary change-over (F6).
- D5 × D9 (the `github-api` allow list against "no issue call"): wording broken (F4).
- D6 × D7 (the dobby's alert is a program post, so D7 does not count it): held.
- D6 × D8 (the dobby's notice is a program post, so D8 does not apply): held.
- D7 × D8 on cross-machine posts: broken (F3). Whether a post D8 refuses still spends D7's bytes is not stated (LOW).
- D8 × parent mail (a tented orch replying to an untented run's agent): broken (F7).
- D8 × D9 (each has its own way forward): held.
- D1's `GIT_CONFIG_COUNT` × the `-c` pins of host-side git and the pusher started outside the tent: held.
- D1's `GIT_CONFIG_COUNT` × hermetic test git under a code-run tent: held. gitkit drops only `protocol.*` entries, and `url.*.insteadOf` reaches only `github.com` URLs.
- D6's offset, truncation and partial-line rules × D1's shared append-only file: held.

**Findings**
1. **MEDIUM, D1 × D6.** The starting section gives a fixed events file under `~/.local/state/tenter/` with "one daily key per hub" but does not make the events file per hub.
   - Two hubs that copy the doc share one events file.
   - Each hub's prime dobby would then alert its own orch about the other hub's budget events.
   - D1 should make the events file name per hub, as it does the daily key, or D6 should say how it handles another hub's starts.
2. **MEDIUM, D4 × `PATTERN-closed-area`.** D4 moves "the area token files" into the new credential directory, but they are not githubclient's to move.
   - The `area-token-` prefix is in `internal/areaengine/file.go`.
   - `areaengine.UserConfigDir` places every area file in lym's config directory.
   - githubclient only receives the path (`internal/githubclient/areatoken.go`).
   - Moving them breaks the area's grant list and areaengine's placement, and the record is silent about this.
   - D4 should leave area token files to areaengine, or state the areaengine change and its grant update.
3. **MEDIUM, D8 × D7, cross-machine.** D8 says "the sender gets a refusal naming the receiver", but a cross-machine post leaves through the Slack relay before the receiving machine judges it.
   - No synchronous refusal can come back, and the bytes have already reached Slack; only D7's budget bounds that.
   - D8 should say the cross-machine refusal is receiver-side and journalled only.
   - D8's acceptance criterion tests same-hub and cross-hub only, so this envelope path is left untested.
4. **LOW, D5 × D9 × D1.** D9's bound says the `github-api` route "allows no issue call", but D1 allows the calls `internal/pullrequest` makes.
   - `PATTERN-github-auth` says closing an issue through go-github happens in `internal/pullrequest`, which is an issue endpoint.
   - D9 should say the route allows no issue creation (`POST .../issues`).
5. **LOW, D3 × D1.** Claude started inside a code run (llm-tier tests) gets the telemetry variable from neither D3, which covers sessions lym starts, nor the policy, which D1 leaves without it.
   - Its non-essential traffic then spends the untrusted budget, which contradicts D3's rationale that the policy needs no telemetry host.
6. **LOW, D4 migration × the running Slack relay and creel daemon.** "A lym process outside a tent that resolves the directory moves each credential file."
   - A relay or daemon still on the old binary that reads the old place loses its Slack tokens after a newer process moves them, until it restarts.
   - The record says nothing on the order between migration and daemon restart.
7. **MEDIUM, D8 × the existing parent channel.** D8 refuses a reply from a tented strand to an untented one.
   - Under a per-worktree switch, a tented orch then cannot answer `--expect-reply` questions from the agents of an untented beam or worktree it parents.
   - The question from the untented agent passes, but the answer is refused, which silently breaks the parent channel for mixed hubs.
   - D8's bound should name this outcome as accepted, or exempt replies to a question the receiver asked.

**Acceptance criteria × decisions**
- D8: the criterion leaves out cross-machine (see F3).
- D7: the criterion does not cover `<machine>::` posts. That is acceptable, since one broad test is enough.
- D6: the criterion leaves out the more-than-10 case. That is a single case, so not flagged.
- D2: the criterion holds against D1.
- All other criteria hold against the decisions they touch.

Tool calls:
1. Grepped areaengine and `internal/githubclient/areatoken.go` for how area token files are placed and reached. My context had only the subagent's mention of `areatoken.go` and the `area-token-*` file in the directory listing, not who owns them.
