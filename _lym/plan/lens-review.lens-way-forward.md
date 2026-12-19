```yaml
lens: way-forward
outcome: reported
```

Way-forward lens review: does each refusal and recovery step the plan adds name a next step, and can that step succeed from the state the refusal leaves?

**Findings**

1. LOW — Card 3, D10 refusal for a layer enforced at approval and missing now. The way forward keeps tenter's approval line next to the layer and `shuttle.tenting`. After D13, every hub's copy is the shipped policy, which sets `required: true` (card 2 takes v0.15.0's fixture). Approving that copy again does not let it start. tenter's next check gives the `required: true` refusal instead (tenter v0.15.0 `cli/command.go:563-575`: `approval.Check` runs first, then `policy.Required && len(missing) > 0`). The card's reason holds only for a copy without `required: true`, but the refusal text is not required to say so. For the shipped copy, the approval step only leads to a second refusal. Evidence: card 3 Intent, the "A layer enforced at the approval and missing now" bullet. Fix: word the approval step as being for a copy without `required: true` only.

2. LOW — Card 2, the stated input for the link refusal. The card says a session can replace the per-hub directory with a link "since the grant on `${agent_cache}` lets a session write the hub's directory's entries but not the root's". Replacing the per-hub directory means writing its parent, which is the root, and the card itself says no grant writes the root. So no session can create that state. The link a session can plant sits beneath the per-hub directory, at a tent setting's value such as `{agent_cache}/go-build`, which card 4's `tentSettings` checks. The refusal and its way forward ("remove the link from a host shell") still work for both. Only the reaching input named in the Intent is wrong. Evidence: card 2 Intent, the "Its input is a per-hub directory a session replaced with a link" sentence; the grant in tenter v0.15.0 fixture `agent-cache: path: "${agent_cache}"`.

3. LOW — Card 4, link refusal raised through `tentSettings`. Card 3's `markOperatorStep` halts the run only when the error matches `tenting.ErrNeedsOperator`. Card 4 does not say that `tentSettings`, or `forAgent` calling it, keeps `ensureBeneath`'s error matchable (wrapped with `%w`). Without that, a link a session planted at `{agent_cache}/go-build` fails the start without the operator mark, and the run never halts for the operator who has to remove it. Evidence: card 4 Intent, the `tentSettings` bullet ("`ensureBeneath(...)` then checks and creates it"), and card 3's `markOperatorStep` bullet. Fix: state that the error matches `ErrNeedsOperator`, and have the link row assert it.

4. LOW — Card 6, npmrc refusal. The way forward is a host-shell step (remove the file, or turn `shuttle.tenting` off), but the refusal carries no operator mark. A run that hits it fails rather than halting for the operator. The tented run agent cannot take either step itself: `fnm-node` is exec-only, and the hub-wide config write is refused to runs. The credential refusal has the same shape, so this matches existing behaviour, and the record asks for no mark. Evidence: card 6 Intent ("It carries no mark, as the credential refusal carries none").

5. LOW — Card 4, a gate config that fails to load. `tentSettings` now fails every tented start (session, revival and code run) on such a load. `hubgeom.sessionEnv` warns and goes on in the same case (`internal/hubgeom/hubgeom.go`, `sessionEnv`). The card's way forward relies on the gateslot load error naming one ("the way forward the load error names"). It does not state a fallback for a load error that names none. The fixer of a hub-wide gate config is the operator, and the error carries no operator mark, so the run fails instead of halting. Evidence: card 4 Intent, the "A load that fails otherwise fails the start" bullet.

6. LOW — Card 7, no home directory found. The Codex agent-cache root is left out with only a warning. The confined Codex session then has no writable cache, and every tent setting under `{agent_cache}` fails at the tool, with no refusal or way forward pointing at the cause. Evidence: card 7 Intent ("A home that cannot be found leaves the root out with a warning through `c.warn`").

**Refusals whose next step works:**
- Card 1 `parseTent` refusals: fix `languages.yaml`.
- Card 2 D13 old-copy refusal: copy the shipped policy, then approve it on each machine after the deploy.
- Card 2 per-hub link refusal: remove the link; the next start recreates the directory.
- Card 3 `required` refusal: restore the layer, or turn `shuttle.tenting` off. The regex `([^;]*)` matches tenter's real line, `cli/command.go:573`: `...missing: %s; way forward: ...`.
- Card 6 home error: set `HOME`.
- Card 8 D9 budget path: raise the budget, then approve again. The dobby's lag line already allows a key a hub sets on purpose (`internal/beamcli/dobbyprime.go:92-96`), so a raised `session_bytes` gets no misleading way forward.

**Tool calls:**
- Grepped tenter v0.15.0 for the two refusal line texts and lym for `AgentPolicyLag` callers. My context did not hold tenter's real line format or who reports policy lag.
- Read tenter v0.15.0 `cli/command.go:560-580` and `internal/beamcli/dobbyprime.go:70-110`. I needed the order of the required check after `approval.Check`, and how the lag line treats a key a hub changes on purpose.
