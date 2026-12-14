```yaml
lens: interactions
outcome: reported
```

Lens: interactions. I checked each pair of decisions that act on the same state.

**Pairs checked**
- D1 report/install trigger × D6 floors: **broken.** A program present but below its floor is never offered for install (finding 1).
- D2 terminal gate × D3 install routes: held. Both routes come after the one prompt, and both are shown verbatim.
- D2 "only shipped table or lym's list" × D5 reading `gate.farm.toolchains` from hub config: held. Hub config names rows, and the rows come from the shipped table.
- D2 "refused sudo stops the sequence" × D3 order (apt first, then user-level installers): **weak** (finding 4).
- D3 re-lookup on PATH × D1 "checks again, exits non-zero": held as written, but untested on the common case (finding 3).
- D3 apt/install exclusive per program × D4 schema: held.
- D4 required block × Open risk (Rust row): held. A miss fails at tier0.
- D5 hub config that does not load × D6 kernel items gated on a hub's `shuttle.tenting`: **gap** (finding 5).
- D6 token and login checks × D7 "every command goes through one runner, so tests start no real process": **broken** (finding 2).
- D1 operator audience × D2 "an agent or the orch can run it to diagnose": held. `clihelp.AudienceOperator` only marks the index ("the operator, or the orch acting for them") and refuses no caller.
- D1 `--language` × D5 dedup by program: held.
- D6 "four kinds … never installed" × D3/D6 `gh` and `cc` via apt: **ambiguous** (finding 6).
- Acceptance criteria against D1–D7: each criterion matches its decisions, apart from the gaps under findings 1, 2 and 3. The Constraint about no row program or package names in Go holds: lym's own list (`git`, `tmux`, `build-essential`, `gh`) is not row data.

**Findings**

1. MEDIUM — D1/D3 × D6. A git or tmux below its floor is reported but never installed.
   - D1 asks only "when anything installable is missing", and D3 installs only "every missing package".
   - On an older Debian, or a machine with a stale git, the verb reports "below its floor" and offers no install. Yet `apt-get install git` would upgrade it.
   - Fix: say that a below-floor item with an apt package joins the install list, and that the re-check then judges the floor again. The acceptance criterion for D6 should cover it.

2. MEDIUM — D6 × D7. The token and login checks start processes outside D7's runner.
   - `internal/githubclient` runs `gh auth token` itself and writes its on-disk token cache.
   - `internal/shuttleengine/claudeengine/loginrenew.go` runs `claude auth status`.
   - Neither goes through the `internal/machinesetup` runner, so D7's claim that "tests start no real process" does not hold for the D6 items.
   - Fix: make the token, login and kernel judges seams of the verb's deps too. Also note that the token check may write githubclient's untracked cache.

3. LOW — D3 × D1. The PATH re-lookup fails on a fresh install.
   - rustup and uv install into `~/.cargo/bin` and `~/.local/bin`. The verb's own process PATH does not gain these, even though rustup edits shell rc files.
   - So the re-check after a successful install reports cargo or uv missing, and D1 exits non-zero.
   - D3 names the docs fallback, but no acceptance criterion pins that the result separates "installed but not on PATH" from "install failed".

4. LOW — D2 × D3 ordering. One failed sudo blocks installers that need no root.
   - D2 says a refused `sudo` stops the whole sequence. apt runs first (D3), so a wrong password also skips the user-level installers, which need no root.
   - Fix: state this as intended, or let a failed apt step skip only apt items.

5. LOW — D5 × D6. A hub whose config does not load hides tenter's kernel items.
   - D5 turns a hub whose config does not load into a warning. That hub's `shuttle.tenting` is then unknown, so if it is the only tenting hub, the kernel items silently disappear.
   - Fix: the warning should say the hub's own needs, kernel items included, went unchecked.

6. LOW — D6 wording. "These four kinds of item are reported only" is ambiguous.
   - It follows a paragraph that also lists git, tmux, `cc` and `gh`, which D3 does install via apt.
   - Fix: name the four kinds: the token, the Claude logins, the Landlock ABI and `legacy_tiocsti`.

**Tool calls**
- Searched `internal/` for `AudienceOperator`: my context lacked what the operator audience does to an agent caller.
- Searched for the `Audience` definition: same question, to find the declaring file.
- Read the start of `internal/clihelp/annotations.go`: it confirms the operator audience is an index label only, not a refusal.
