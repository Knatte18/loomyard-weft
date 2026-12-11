```yaml
lens: existing-paths
outcome: reported
```

Existing-paths lens: trace each state, file or setting the decisions change against the code that already writes or reads it.

**Paths traced, per decision**

- D1 `github` route without receive-pack, against `runpusher` start (`internal/runpusher/start.go:175`): survives. A tented process starts no pusher.
- D1 refusal of a marked `lym board intake close`, against the intake stencil (`_bolt/_lym/stencils/beam/beam-template-intake.md:35,38`): breaks. The tented intake agent is told to close issues with that verb.
- D1 refusal of a marked `lym loom land`, against `internal/loomcli/landingdeps.go`: not settled. No `InsideEnv` read exists there today, so this is new behaviour, and which caller runs it in a tent is unread.
- D2 revivals, against `reedengine.SetRevival` and `revivalCmd` (`internal/reedengine/lock.go:85-104`) and the three install sites (`internal/reedcli/cli.go:137`, `internal/battencli/wire.go:1376`, `internal/areacli/inside.go:273`): breaks.
- D2 session launch, relaunch and tenting restart, which write `RunState.Tented` (`relaunch.go:85`, `accountrelaunch.go:277`, `run.go:786`): survives.
- D4 area token move, against the area grant (`internal/areaengine/ruleset.go:54` via `areacli/hub.go:39` `tokenDir()` from `TokenFile`): survives. The grant follows `TokenFile`.
- D4 area token move, against the area's git credential helper (`internal/areacli/gitcredential.go:75-79`), which runs inside the area outside any tent: breaks. The area grants that directory read-only, so the migration D4 says such a process runs cannot run there.
- D4 migration that removes or moves an old-place file, against older binaries' readers: breaks. Those are the Slack relay and inbound readers (`internal/slackengine/relay.go:333`, `inbound.go:746`, `arearelay.go:44`) and an older area credential helper.
- D4 Slack presence, socket lock and peers kept in place, against `slackcli/hook.go:132-172` and `hubgeom.SlackMachine`: survives.
- D8 receiver `RunState.Tented` after a revival: breaks, through the D2 revival break.
- D8 orch receiver via `orchengine.State.RunDir` (`internal/orchengine/state.go:94-98`): survives once revivals write `Tented`.
- D8 `lym loom decision add` mail, which posts from the verb's own process with a strand claim and then a program fallback (`internal/loomcli/decision.go:2058-2095`): survives. It is judged as a tented sender.
- D6 dobby state file beside the tenter policy fingerprint (`internal/dobbyengine/tenterpolicy.go:53`): survives.

**Findings**

1. **BLOCKING, design** — `_lym/discussion/decision-record.md:130-133` (D2 revival bullet; same premise at D8 `:270-271`).
   - **Summary:** `RevivalWrap` cannot take the revived session's run directory from its caller.
     Each caller installs one rewrite per reed engine at wiring time, before any strand is known.
     The rewrite gets only the replayed line; `revivalCmd` holds the `Strand` but passes just the line.
     So under a policy that declares `account_dir`, every tented revival has no account to name and refuses, by D2's own last bullet.
     D8's revived receiver never gets `Tented` written either.
     The record parks this under Open risks as "unread".
   - **Evidence:** `internal/reedengine/lock.go:85-104`, `internal/reedcli/cli.go:137`, `internal/battencli/wire.go:1376`, `internal/areacli/inside.go:273`, `internal/shuttleengine/tenter.go:153-160`.
   - **Fix:** D2 states that reed's revival hands the rewrite the revived strand, and names the record that maps a strand to its run directory and account. Drop the Open risk.

2. **MEDIUM, design** — `_lym/discussion/decision-record.md:81-84` (D1, marked intake and land refusals).
   - **Summary:** The intake stencil tells the tented intake agent to close issues with `lym board intake close`, which D1 now refuses.
     Under tenting, every intake run's close step fails and waits for a host shell.
     The record does not say so, and Open risks calls whether these verbs run in a tent "unread".
     The refusals are also not in Scope's In list and have no acceptance criterion.
   - **Evidence:** `_bolt/_lym/stencils/beam/beam-template-intake.md:25,35,38`, `internal/boardcli/intake.go:152-179`.
   - **Fix:** D1 names the intake agent as the tented caller, states what its run does with the refusal (the stencil's step changes, or the operator closes the issues), and adds the refusals to Scope and the acceptance criteria. Drop the Open risk.

3. **MEDIUM, design** — `_lym/discussion/decision-record.md:172-177` (D4 migration).
   - **Summary:** D4 says any lym process outside a tent migrates under a lock.
     The closed area's git credential helper is such a process: it resolves the config directory and reads `TokenFile` inside the area.
     The area grants the token directory read-only and grants no write on `~/.config`, so the migration cannot move, remove or lock there.
     The record does not say whether area processes skip the migration or fail on it.
   - **Evidence:** `internal/areacli/gitcredential.go:75-79`, `internal/areaengine/ruleset.go:46-56`.
   - **Fix:** D4 says that a process inside a closed area skips the migration and reads only the new place, and that the area start's host-side step migrates first.

4. **MEDIUM, design** — `_lym/discussion/decision-record.md:186-188` (D4 Bound).
   - **Summary:** The Bound covers an older binary writing the old place, not an older binary reading it.
     Once the migration moves or removes the old-place `slack.json`, an older binary's Slack relay on another hub fails its token read on its next start.
     An older area credential helper fails the same way on an area token.
   - **Evidence:** `internal/slackengine/relay.go:333`, `internal/slackengine/inbound.go:746`, `internal/slackengine/arearelay.go:44`, `internal/areacli/gitcredential.go:79`.
   - **Fix:** D4's Bound states the outage for older binaries and makes deploying to every hub of the machine a precondition of turning tenting on. Alternatively, the migration copies rather than moves until no older binary remains.

**Tool calls**

1. The intake stencil's close steps, `areacli/gitcredential.go` and the Slack token readers: the manifest had only a grep hit for the stencil, and lacked the helper's read path and the token readers.
2. `areaengine/ruleset.go` grants and `slackengine/relay.go` `missingTokenExit`: the access mode of the area's token directory and when the relay reads its token were not in context.
3. The Slack and token directories in `areacli/geometry.go`, and the `lymConfigDir` callers: needed to tell which area processes resolve the config directory.

I created no throwaway repository.
