```yaml
lens: interactions
outcome: reported
```

Task: interactions lens. I checked every pair of decisions that act on the same state, then each acceptance criterion and constraint against the decisions it touches.

**Pairs checked**

- D1 × D2 (`anthropic` route's `authorization_tokens` uses `${account_dir}`, which D2 fills): held for session launches and code runs. A code run sets `CLAUDE_CONFIG_DIR` to `account_dir`, or leaves it unset for `~/.claude`, so the Claude token matches the pin. Breaks only on the revival path; see I2.
- D1 × D3 (`env.keep` vs the name D3 re-sets inside tenter): held.
- D1 × D4 (route credential files vs D4's token-file move and launch check): held. Tenter refuses any grant that reaches a route's credential file (Constraint), and D4 covers lym's own files.
- D1 × D4, closed area (`GIT_CONFIG_*` replaced, area token moved): held. The tent's Landlock stacks inside the area's, so the moved `area-token-*` directory is not reachable from the operator's grant.
- D1 × D5 (`LYM_GITHUB_API_URL` set by D1, read by D5; the `github-api` route allows GET only): held for reads. The only POST in `internal/pullrequest` is `graphQL`, used by `SetDraft` (a write), at `internal/pullrequest/client.go:283-302`.
- D1 refusals × D1 "No tented lym path needs a GitHub write" × the intake agent: **broken** (I1).
- D1 × D9 (`github-api` allows no write; selfreport refuses): held.
- D2 × D3 (both put names on the code run's env list inside tenter): held.
- D2 × D4 (launch check and code-run check migrate, then probe; a code run nested inside a tented session): held. The nested probe runs inside the outer tent, which by its own check reads no token file.
- D2 × D8 (both rest on `RevivalWrap` getting the revived strand's run directory): **broken** (I2).
- D4 × D5 (a tented process reads no token; inside a tent the old place is never read): held.
- D4 × D7 (Slack presence and lock stay readable for the tented orch's hook; `slack.json` moves): held.
- D5 × D9 (Bounds agree on an unmarked tented process): held.
- D6 × D7 (dobby alerts are a program post from outside every tent, so uncounted; the host is bounded in D6's Bound): held.
- D6 × D8 (Notice to orch is program mail from outside every tent, so outside the rule): held.
- D7 × D8 (same tented judgement; cross-machine posts are counted by D7 and dropped by D8's receiver): held.
- D8 × D2 code runs (a tented code run is in no pane, judged by namespace): held.
- D8 × `lym loom decision add` (posts from the verb's own process, `internal/loomcli/decision.go:2058-2095`, so a tented pane is a tented sender): held.
- D8 × the tenting-switch restart and relaunch (they already write `RunState.Tented`: `relaunch.go:85`, `accountrelaunch.go:277`): held.

**Criteria and constraints checked**

- D1 tier0 loader test: held. tenter v0.2.0 exports `tenter.Policy` and the route types through `tenter/facade.go`.
- D1 refusals of `lym loom land` and `lym board intake close`: no acceptance criterion, and Scope's In list does not name them (I3).
- Body-selector Constraint × D1 `deny_body`: held (`guard.go:87-127`).
- Constraint that the launch check guards git config × D1's `insteadOf` set through the environment: held. The pusher outside the tent reads repository config only.
- Declared PATTERN-tent-exits text × D4's presence, lock and peers files: held, since those files are not credentials.
- D4 and D6–D9 tests name a tier: held.

**Findings**

- **I1** — BLOCKING, consistency, `_lym/discussion/decision-record.md:78`
  - **Summary:** D1 says "No tented lym path needs a GitHub write" and has a marked `lym board intake close` refuse with "run the verb from a host shell". But the intake agent is a cold LLM session that lym starts, so it is tented while `shuttle.tenting` is on. Its stencil has it close issues with `lym board intake close`. Under tenting, every intake close refuses, and the way forward names a step the agent cannot take. The Open risks line that leaves "whether `lym board intake` runs inside a tent today" unread defers that fact.
  - **Evidence:** `_bolt/_lym/stencils/beam/beam-template-intake.md:1-3,35,38`; `internal/hubissues/hubissues.go:235,247` (comment and close are writes); `decision-record.md:78-84,366-368`.
  - **Fix:** Name the intake agent as a tented path that needs a write, and either:
    - give its close a host-side carrier, such as the dobby or the operator; or
    - state in D1's Bound that tenting disables intake closes, with the operator's way forward.
  - Settle `lym loom land` (Finalize's process) the same way, and drop the Open risks line.
- **I2** — BLOCKING, design, `_lym/discussion/decision-record.md:130-133` (D2), with D8 at `:270-272`
  - **Summary:** D2's revival account and D8's revived-receiver record both rest on "`RevivalWrap` takes the revived session's run directory from its caller". But each caller installs one rewrite per reed engine at wiring time: `reedcli/cli.go:137`, `battencli/wire.go:1376` and `areacli/inside.go:273`, each through `SetRevival`. The engine calls that rewrite with the stored line alone (`reedengine/lock.go:85-103`; `revivalCmd` holds the `Strand` but passes only `line`). So no caller has a per-strand run directory to give. With D2's rule that "A start with no account to name refuses", every tented revival under a policy declaring `account_dir` refuses, and D8's receiver record is never rewritten. The record parks this under Open risks instead of settling it.
  - **Fix:** Settle how the revived strand's run directory reaches the rewrite: pass the revived `Strand`, with its name or GUID, to the revival rewrite and resolve the run directory from it. Name which record maps a strand to its run directory, and drop the Open risks line.
- **I3** — MEDIUM, consistency, `_lym/discussion/decision-record.md:81-84`
  - **Summary:** D1 adds new refusals in `internal/loomcli/landingdeps.go` and `internal/boardcli/intake.go`. Neither file reads `tenting.InsideEnv` today: the only users are `internal/tenting` and `runpusher/start.go:152`. Scope's In list does not name these refusals, and no acceptance criterion holds them.
  - **Fix:** Add both refusals to Scope's In list, and add one broad acceptance test holding that a marked land and a marked intake close refuse before any GitHub write, with its tier.

I created no throwaway repository.

**Tool calls**

1. grep of the intake stencil for `intake close`, lym's imports of tenter, and the listing of tenter's public `tenter/` and `cli/` directories: to check that a tented agent runs `intake close`, and that a public policy loader exists for D1's test. The manifest had only a grep hit for the stencil.
2. grep of tenter's `facade.go` and `tenter.go` exported API, the intake stencil's runner lines, and a search of `shuttleengine` for a function that finds a run directory from a strand: to confirm the loader types, who runs intake, and whether a strand-to-run-directory lookup exists. That search returned no result.
