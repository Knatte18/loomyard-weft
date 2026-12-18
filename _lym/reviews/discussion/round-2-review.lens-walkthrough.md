```yaml
lens: walkthrough
outcome: reported
```

Walkthrough lens: each decision traced end to end through one concrete case, with the data each step actually receives.

**Decisions walked**

- **D1** — case: lym bumps `go.mod` and copies tenter's fixture. Purpose met: `agentpolicy_test.go` ties the two copies together, so one change carries both.
- **D2** — case: a tented session runs `lym gate test`. The gate child's inside variables are only `HolderVars` (GOFLAGS and the slot lease), so nothing overrides the `TMPDIR` tenter gives the nested start. `startTempDir` keeps lym's own writes under its temp root. Purpose met.
- **D3** — case: policy review. Purpose met: no placeholder takes a tool's answer.
- **D4 (creation)** — case: a Go hub's first Claude launch. `createGoCachesAhead` creates the cache before Prepare, then `forAgent` fills `${agent_cache}` and creates the `{agent_cache}` values. Purpose met.
- **D4 (Codex)** — case: a Codex launch with tenting on. `prepareLaunch` and `open.go` run `createGoCachesAhead` first, set `spec.Confined`, and Prepare adds the per-hub root built from `dirs.Board`. That root reaches the launch the way the records and git-dir roots do today, not through the static `configuredWritableRoots` list. Purpose met.
- **D4 (refusal)** — case: the cache path is a link. The start is refused at `forAgent`, but the run does not halt for the operator (finding 1).
- **D5** — case: a TypeScript tented session. `npm_config_cache` beneath the cache replaces the session setting. Purpose met on values. The `env.keep` step does not match how lym delivers variables (finding 2).
- **D6** — case: fnm's `/run/user/.../bin` entry in a session start. `sessionPath` gains the resolved value, which is written in place of `outerPathTail`, and the shim stays first. Purpose met for launch. The code-run case through `codeRunPath` is also met.
- **D7, D8, D11** — policy edits only. Purpose met.
- **D9** — case: a cold `npm ci` in a TypeScript hub. Refused at `session_bytes`, as the bound says. Purpose met.
- **D10** — case: a check start with `required: true` on a machine without `namespaces`. tenter's `command.go:571` line comes back inside `ErrRefused` with tenter's output (`tenting.go:882`), and `checkStart` sends it to `refusedStart`. The new way forward is placed there and the operator-approval mark is kept. Purpose met.
- **D12** — docs only. Purpose met.
- **D13** — case: a hub whose `_tenter` copy predates this design. `forAgent` refuses it, but the run does not halt for the operator as D13's bound says (finding 1).

**Findings**

1. **MEDIUM, design** — `_lym/discussion/decision-record.md:207-210` (D13), also `:81` (D4's refusal).
   - **Summary:** D13 and D4 put their refusals in the start's resolution (`forAgent`), and an error from there carries no refusal mark. So "its runs halt until the operator acts" does not hold. The shed driver halts for the operator only on a stop marked `RefusalOperatorApproval`. An unmarked start error falls to the tackler or to hand-back.
   - **Evidence:**
     - `internal/shuttleengine/tenter.go:263` and `internal/shuttleengine/tenterreach.go:190` are the only `MarkRefusal(RefusalOperatorApproval, …)` sites.
     - `internal/sheddriver/driverules.go:319,356` (`awaitsApproval`) and `:348-352` (the tackler and hand-back fallbacks).
     - `internal/tenting/tenting.go:368-372` (forAgent returns plain errors) and `internal/shuttleengine/tenter.go:159-162,758-765` (the callers wrap them without a mark).
   - **Fix:** in D13, name where the old-copy refusal gets the operator-approval mark, for example at `tentConfinement`'s callers or by `forAgent` returning an error `refusedStart` recognises. Or change D13's Bound to the halt that actually follows. D13's criterion should assert the mark, as `ARefusedStartStartsNoSession` does with `wantRefusal`.

2. **LOW, consistency** — `_lym/discussion/decision-record.md:102` (D5) and `:230` (the PATTERN-language-table Constraint).
   - **Summary:** D5 and its Constraint say `env.keep` must list every tent variable "because tenter passes only kept variables". But lym already sets the variables a start needs inside the confinement, through the `env` program after `tenter run --`, precisely because tenter keeps only listed names. The record never says which of the two routes carries the tent settings.
   - **Consequence:** if the settings go through `Confinement.Env`, the keep entries add nothing. They would also let the caller's own value of a conditionally unset variable into the tent, such as `NUGET_FALLBACK_PACKAGES` when the host folder is missing. They also tie a tier-0 test to a coupling the delivery does not need.
   - **Evidence:** `internal/tenting/paneline.go:22-24,41-66` (`LineWithEnv` sets `c.Env` and the `env` names inside the confinement).
   - **Fix:** in D5, name the route (`Confinement.Env` inside the line, or tenter's `env.keep`). Drop the `env.keep` listing and its test if the route is `Confinement.Env`.

Tool calls:
1. `internal/gaterun/child_unix.go` and `gateslot.HolderVars`: to see which variables a nested gate child sets inside, for D2's `TMPDIR`.
2. `internal/sheddriver/driverules.go` around `awaitsApproval`, and `checkOf`'s error: how a refused start halts, and whether tenter's output reaches `refusedStart`.
3. A grep for every `MarkRefusal(` site: to confirm `forAgent`'s errors get no mark.
4. An attempt to find the caller of the revival builder in `tenter.go`: it returned nothing usable, and no finding rests on it.

No throwaway repository created.
