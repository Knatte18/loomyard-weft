```yaml
lens: interactions
outcome: reported
```

Lens: interactions. I checked each pair of the record's Decisions that act on the same state.

**Pairs checked**
- D1 `env.set LYM_GITHUB_API_URL` × D5 marked-call routing: held.
- D1 `github-api` allow list × D9's refusal (no issue creation): held.
- D1 `env.keep` × D2 account choice for code runs (`CLAUDE_CONFIG_DIR`): broken (F2).
- D1 `authorization_tokens ${account_dir}` × D2 fill at every start: held for session launches.
- D1 `GIT_CONFIG_*` insteadOf × Constraint on gitexec `-c` pins: held. `internal/gitexec/confine.go` resets no `GIT_CONFIG_COUNT`.
- D1 `GIT_CONFIG_*` × D1's gitkit drop of `url.*` and its acceptance criterion: held.
- D1 `gh auth setup-git` × D4's `hosts.yml` check: held. Tented git goes to `127.0.0.1`, so gh's helper for github.com is not used.
- D2 × D3 (both change the tented launch line and code-run env): held.
- D4 credential-directory move × D5 (no token in a tent): held.
- D4 × D9 (an unmarked process in a tent holds no token): held.
- D4 credential-directory move × D7's turn-end reply hook (presence and forwarding files in the same directory): broken (F3).
- D7 Slack budget × D8 tented-to-untented refusal (posts to `<shortname>:SLACK`): broken (F1).
- D6 alerts × D7 counting: held. Program posts are not counted.
- D6 alerts × D8: held. Mail from programs is outside the rule.
- D6 events path × D1 per-hub events file: held.
- D7 bound × D8 cross-hub and cross-machine paths: held as stated.
- Acceptance criteria × D7/D8: the D8 test omits the tented-to-program case F1 turns on. Covered by F1.

**Findings**

F1. BLOCKING, design, `_lym/discussion/decision-record.md` D8 (lines 225–239) against D7 (lines 204–221).
- Summary: D8's receiver rule judges every lym program untented, so D8 refuses every tented strand's post to `<shortname>:SLACK`. D7's budget and the hook's once-a-day warning then never apply, and a tented orch has no Slack at all.
- Mechanism: D8 says "A receiver is untented unless its worktree has `shuttle.tenting` on and lym's record of its session's last launch says tented". A program receiver such as `<shortname>:SLACK` has no session launch record (`internal/shuttleengine/rundir.go:168`). D8's exemption covers only mail *from* lym's programs.
- D7 meanwhile counts and allows tented posts to `<shortname>:SLACK`, and its acceptance criterion assumes they get through.
- The reply hook posts the orch's turn to that program as the orch (`internal/slackcli/hook.go:193-198`).
- Fix: D8 exempts program receivers, or names which ones; the D8 acceptance test adds that case.

F2. MEDIUM, design, decision-record D1 `env.keep` (lines 62–65) against D2 (lines 128–130) and D3's code-run clause (line 141).
- Summary: D1's `env.keep` drops `CLAUDE_CONFIG_DIR`, which D2 relies on for code runs.
- Mechanism: D2 has a code run started from a session read the account from "the `CLAUDE_CONFIG_DIR` it inherits". A code run started from inside a tented session is a nested tenter start. The variable reaches the inner program only if lym passes it through `Argv`'s env, which no Decision asks for.
- Consequence: the Claude an llm-tier test starts runs on the default `~/.claude` account, while `account_dir` pins the session's account, so the `anthropic` route refuses its token. The reverse also happens: a nested code run that reads the variable as unset passes the default account.
- Evidence: Claude launch lines export `CLAUDE_CONFIG_DIR` (`internal/shuttleengine/claudeengine/claudeengine.go:193`, `accountenv.go:154`).
- Fix: D2 or D3 states that a tented code run gets `CLAUDE_CONFIG_DIR` set to the `account_dir` it passes; D2's acceptance test checks it.

F3. BLOCKING, design, decision-record D4 (lines 148–171) against D7 (line 210).
- Summary: D4 moves githubclient's credential directory, but that directory also holds Slack's presence file, socket lock and peers file, which the tented orch's turn hooks read and write.
- The tented orch's hooks are children of Claude, so they run inside the tent (`internal/slackcli/hook.go:169`, `area.go:69,81`; paths in `internal/hubgeom/slackgeom.go:29-32`).
- D4's own rationale says Landlock cannot exclude a file inside a read grant. So either the operator grants the new directory, and D4's check refuses the launch because `slack.json` is readable, or the hook cannot read presence: "reading the presence failed", and the reply is lost to Slack.
- That makes D7's hook refusal warning unreachable, and D4 says nothing of these files: only "those two files" migrate.
- Fix: D4 moves only the two credential files, or moves the Slack state files to a place a tent may read, and names what the tented hooks need.

**Tool calls**
1. Read `internal/slackcli/hook.go` 160–230 and grepped `PresencePath`: my context lacked how the reply hook reaches presence.
2. Grepped `internal/gitexec/confine.go` for `GIT_CONFIG` and `internal/shuttleengine` for `CLAUDE_CONFIG_DIR`: my context lacked whether gitexec resets the config list and how launches set the account directory.

I created no throwaway repository.
