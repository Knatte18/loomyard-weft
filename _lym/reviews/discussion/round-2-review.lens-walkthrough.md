```yaml
lens: walkthrough
outcome: reported
```

Lens: walkthrough. I traced one concrete case through each decision's mechanism, D1 to D10, and checked that each step gets the input the step before it hands over.

**Cases traced**
- **D1, case 1: an intake agent under tenting closes an issue as noise.** Purpose missed.
  - The agent is an LLM session, so it is tented.
  - It follows the intake stencil's step and runs `lym board intake close`.
  - D1's refusal marked by `tenting.InsideEnv` stops it before the comment and close. The way forward is "run the verb from a host shell", which an agent cannot do.
  - D1's premise, "No tented lym path needs a GitHub write", is false.
- **D1, case 2: a tented git fetch of the hub's origin.** Purpose met.
  - `insteadOf` rewrites the URL to `http://127.0.0.1:<port>/github/...`.
  - `NO_PROXY` covers loopback, so the request reaches the `github` route, which allows `upload-pack`.
- **D2, case: a reed resume after a tmux server restart replays a tented session on numbered account 2.** Purpose missed; the mechanism has no input to use.
  - The wiring installs `RevivalWrap` once per engine at construction (`reedcli/cli.go:137`, `battencli/wire.go:1376`, `areacli/inside.go:273`), before any strand is known.
  - `revivalCmd` hands the rewrite only the line (`reedengine/lock.go:91-99`).
  - The reed `Strand` record holds no run directory (`reedengine/state.go:22-60`).
  - So no caller has a per-session run directory to pass, and the rewrite cannot learn one. Under D2's own rule ("A start with no account to name refuses") every tented revival then refuses.
- **D3, case: a tented session's relaunch.** Purpose met. The line carries the variable, re-set by name inside tenter.
- **D4, case: an older binary on another hub rewrites the token cache at the old place, then a new launch runs.** Purpose met. The migration replaces the new-place file before the check probes.
- **D5, case: a marked `lym board intake list` inside a tent.** Purpose met for reads.
  - The call goes to `LYM_GITHUB_API_URL`, and the route allows the `Issues.ListByRepo` GET.
  - D1 cites the `GET /user` read as `internal/hubissues`'; it is `githubclient` (`githubclient.go:63`). This is cosmetic.
- **D6, case: one `budget` event for a host while the Slack button is on.** Purpose met.
  - One orch line goes through `Notice` and one Slack line through `KnockOffDeps.Slack`, each destination with its own offset.
- **D7, case: a tented orch's Slack reply.** Purpose met. creel counts it against the key.
- **D8, case: a tented strand posts to a sibling receiver that was revived under tenter.** Purpose missed.
  - The receiver rule reads `RunState.Tented`, which D8 has the `RevivalWrap` path write "in the run directory its caller passes (D2)".
  - Per the D2 trace, no caller has that directory. The record keeps the pre-revival launch's value, so a receiver revived untented after a tented launch reads as tented and is delivered to.
- **D9, case: a marked `lym selfreport create`.** Purpose met. It refuses before any GitHub call.
- **D10, case: the run files the note.** Purpose met.

**Findings**

1. **MEDIUM, design. `_lym/discussion/decision-record.md:130-133` (D2, revival bullet).**
   - Summary: D2 has `RevivalWrap` "take the revived session's run directory from its caller". The callers install one rewrite per engine before any strand is known, and the rewrite gets only the stored line. No run directory reaches it, so every tented revival under a policy declaring `account_dir` refuses.
   - Evidence: `internal/reedengine/lock.go:85-99` (`SetRevival`, `revivalCmd` pass only `line`); `internal/reedengine/state.go:22-60` (`Strand` has no run directory); `internal/reedcli/cli.go:137`, `internal/battencli/wire.go:1376`, `internal/areacli/inside.go:273` (one rewrite per engine).
   - Fix: D2 names a per-strand hand-off, such as the rewrite taking the strand and finding its run directory by GUID or session. Then drop the matching Open risk.

2. **MEDIUM, design. `_lym/discussion/decision-record.md:269-272` (D8, receiver rule).**
   - Summary: D8 judges a revived receiver by the `RunState.Tented` that the `RevivalWrap` path writes "in the run directory its caller passes". By finding 1, no such directory reaches that path, so the record keeps the previous launch's value. A receiver whose last launch was tented but whose revival ran untented (switch on, no tenter on `PATH`) reads as tented and gets the tented sender's mail.
   - Evidence: same as finding 1; `internal/shuttleengine/tenter.go:175-178` (a revival with no tenter starts unconfined).

3. **MEDIUM, design. `_lym/discussion/decision-record.md:78-84` (D1, "No tented lym path needs a GitHub write").**
   - Summary: The beam intake stencil has the agent run `lym board intake close`, a comment-and-close. Under tenting D1 refuses it with a host-shell way forward the agent cannot take, so the claim is false and intake's close step breaks with nothing replacing it.
   - The support log's walkthrough 4 entry still says the route allows comments and closes, which contradicts D1.
   - Evidence: `_bolt/_lym/stencils/beam/beam-template-intake.md:35,38`; `internal/hubissues/hubissues.go:235,247`; `_lym/discussion/support-log.md:81`.
   - Fix: D1 states what happens to the intake close step under tenting, such as the agent leaving the close to the operator or the orch from a host shell. Then correct the support log's walkthrough 4 line.

4. **NIT, consistency. `_lym/discussion/decision-record.md:72`.**
   - Summary: D1 attributes the `GET /user` read to `internal/hubissues`; it is `githubclient`'s `Users.Get`.
   - Evidence: `internal/githubclient/githubclient.go:63`.

I created no throwaway repository.

Tool calls:
1. I grepped the intake stencil for `intake close`, `githubclient`/`hubissues` for the `/user` read, and read the reed `Strand` struct. My context had only a grep hit on the stencil, not where `/user` is read, and not the `Strand` fields.
