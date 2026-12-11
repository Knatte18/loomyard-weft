```yaml
lens: bound-breaker
outcome: reported
```

Task: bound-breaker lens. I attacked every bound, guard and claim about existing code in the decision record. Five claims broke and one is a LOW edge case.

**Claims attacked**
- D1, "A process inside a tent starts no pusher": held (`internal/runpusher/start.go:175-178`).
- D1, "No tented lym path needs a GitHub write": **broken**, see BB-2.
- D1, `deny_body` reaches nested content-block sources: held. `matchesElements` descends one array level per `[]` (tenter `internal/proxy/guard.go:87-127`). A non-JSON body is refused (`route.go:241-244`). The 16 MiB guarded-body cap matches the README (`route.go:23`).
- D1 Bound, a trusted route allows no write: held for the routes as written.
- D2, "`RevivalWrap` takes the revived session's run directory from its caller": **broken**, see BB-1.
- D4 Bound, "the check opens each file that exists, at start", where the only gap named is an older binary writing mid-session: **broken**, see BB-4.
- D4, migration is safe beside older lym binaries: **broken**, see BB-5.
- D4, migration clears a token file present at both places: held, except equal mtimes (BB-7).
- D5 Bound, every tented process reaches only the routes' reads: held.
- D6 Bound, "at most 253 bytes in one line per budget and host a day for each destination": **broken**, see BB-3.
- D7 Bound, machine total is the key times its tented hubs: held. Cross-hub creel takes only strand receivers (`internal/creelengine/crosshub.go:71`).
- D8, a sender in no pane, or one whose tenting is unreadable, counts as tented: held. `resolveSender` already refuses an unreadable peer that is in no pane (`identity.go:84-85`).
- D8, `lym loom decision add` mail from a tented pane is a tented sender's: held. It posts from the verb's own process (`internal/loomcli/decision.go:2068-2095`).
- D8 Bound, "creel is the one channel this closes. Two instruction channels remain": **broken**, see BB-6.
- D9 Bound, an unmarked tented process gets no GitHub write: held.

**Findings**

- **BB-1. BLOCKING, design.** Location: `_lym/discussion/decision-record.md:130-132` (D2), also `:270-271` (D8).
  - Summary: D2 and D8 have `RevivalWrap` get the revived session's run directory from its caller, but no caller knows which session a given rewrite is for.
  - Evidence: each caller installs one rewrite per reed engine when it starts (`internal/reedcli/cli.go:137`, `internal/battencli/wire.go:1376`, `internal/areacli/inside.go:273`). The engine calls that rewrite with the line alone, for every strand it revives (`internal/reedengine/lock.go:85-104`, `revivalCmd`).
  - Effect: there is no run directory or account to pass. Under a policy that declares `account_dir`, D2's no-account rule then refuses every tented revival. D8's `RunState.Tented` write for revived sessions has nowhere to go.
  - The record defers the question itself under Open risks (line 369).
  - Fix: the revival seam passes the revived strand's identity, and the record says how the strand maps to its run directory.

- **BB-2. MEDIUM, design.** Location: `_lym/discussion/decision-record.md:78-84` (D1).
  - Summary: the claim "No tented lym path needs a GitHub write" is false.
  - Evidence: the intake agent's stencil has it run `lym board intake close` (`_bolt/_lym/stencils/beam/beam-template-intake.md:35,38`). That command comments on the issue and closes it (`internal/hubissues/hubissues.go:235,247`).
  - Effect: the intake agent is an LLM session, so under `shuttle.tenting` it runs tented. D1's new refusal of a marked `lym board intake` removes the stencil's close step, and the record says nothing about it. Open risks line 366 calls this "unread", but it is settled: intake runs inside a tent.
  - Fix: D1 states the intake close regression and its way forward, or drops the claim.

- **BB-3. MEDIUM, design.** Location: `_lym/discussion/decision-record.md:219-228` (D6 Bound).
  - Summary: the per-host dedupe puts no total bound on program-chosen text, because the program chooses the host names.
  - Evidence: each tenter start writes a `new_hosts` budget event naming a host the program picked (tenter `internal/proxy/budget.go:108-111`). A host that would pass `host_bytes` is refused with an event of its own (`budget.go:116-121`). These events charge no bytes against the daily budget.
  - Counterexample: every code run or session start emits fresh host names. Each distinct host is a new budget-and-host pair for D6, so each alerts both destinations with up to 253 chosen bytes. The line count grows with the number of starts, outside D7's budget.
  - Also: Constraint line 339-340 says only a per-host budget event carries `host`, but `new_hosts` events name one too.
  - Fix: a per-day cap on alert lines for each destination, or no host text in the line.

- **BB-4. MEDIUM, design.** Location: `_lym/discussion/decision-record.md:180-188` (D4 check and Bound).
  - Summary: the check opens only files that exist when the session starts. A token file created later at the new place is readable by a tent whose grant covers the new directory.
  - Counterexample: the new directory holds no `credentials.json` or `slack.json` at launch, so the check passes. Then an unconfined process caches the token after `gh auth token`, or `lym slack setup` writes `slack.json`. The running tent can now read the token.
  - The Bound names only the older-binary write. This breaks the declared PATTERN-tent-exits text "no lym credential readable in a tent".
  - Fix: probe the directory itself, as the write check does.

- **BB-5. MEDIUM, design.** Location: `_lym/discussion/decision-record.md:164-178` (D4 migration).
  - Summary: the migration moves token files away from older lym binaries that still read the old place, and the Bound does not say so.
  - Evidence: an area running an older deployed lym reads its token at `areaengine.TokenFile(configDir, …)` under the old config directory (`internal/areacli/gitcredential.go:79`). An older Slack daemon reads `slack.json` there through `hubgeom.SlackMachine` (`internal/hubgeom/slackgeom.go:24-34`).
  - Effect: once a newer binary migrates, the old area's git credential helper and the old Slack relay find no token. That area's fetches and pushes fail, and its Slack reconnect fails, until it is redeployed. The GitHub token cache alone falls back to `gh`.
  - Fix: the Bound names this, or the migration leaves the old file for binaries older than the change.

- **BB-6. MEDIUM, consistency.** Location: `_lym/discussion/decision-record.md:291-295` (D8 Bound).
  - Summary: the Bound lists two remaining instruction channels and leaves out reed's tmux socket.
  - Evidence: the board entry `tmux-verbs-outside-tent` says lym verbs reach tmux through `$TMUX_TMPDIR` or `/tmp/tmux-<uid>`. It also says "A tented session that reaches the tmux socket can send keys to any pane, whose shells run outside every tent". Dropping `TMUX*` from `env.keep` (D1, line 48) leaves the `/tmp/tmux-<uid>` fallback reachable.
  - Effect: the channel stays open, and it runs commands unconfined rather than only passing instructions.
  - Fix: D8's Bound names the tmux socket as a remaining channel and points to `tmux-verbs-outside-tent`.

- **BB-7. LOW, design.** Location: `_lym/discussion/decision-record.md:174-175` (D4).
  - Summary: the migration rules cover only an old-place file that is newer or older than the new-place one, not one with the same mtime.
  - Effect: an equal-mtime old-place file stays. The launch check then refuses it at every launch, and its way forward ("deploy the current lym … and start again") never clears it.

No throwaway repositories created.

Tool calls:
1. Grepped `beam-template-intake.md` for `intake close`, to confirm the intake agent runs it. The manifest had only the file name.
2. Grepped tenter `internal/proxy/budget.go` for how budget events are written and charged, to test D6's bound. The manifest lacked the budget code.
3. Ran `lym board get tmux-verbs-outside-tent --body`, to check the tmux channel against D8's list of remaining channels. The entry was not in context.
