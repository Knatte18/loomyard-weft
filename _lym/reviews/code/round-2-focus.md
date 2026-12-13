---
round: 2
focus:
  - "Inside a tent, does each refusal reach the caller before anything is written, ended or spawned? Look at `stopAll` in internal/beamcli/hubstop.go (it starts a detached stop whose failures go to lym's log), `start` in internal/beamcli/cli.go (`hubreconcile.Ensure` against the refusal from `orchcli.BeamUp`), `EndForCancel` in internal/pairteardown/cancel.go, and `EndSession` in internal/pairteardown/teardown.go, including its skipped-checks path and the gone-worktree branch of `endReedSession` in internal/pairteardown/reedsession.go that calls `reedengine.EndSessionByName`."
  - "In a hub with no task pairs, what do a tented `lym tender status`, `pause` and `resume`, and the pause made by beam stop, answer when the prime's wiring in `HubDeps` (internal/tendercli/deps.go) refuses? Does internal/tendercli/doc.go state which verbs refuse as the code behaves?"
  - "Do the rule under `Verbs with no request` in pattern/PATTERN-strand-broker.md, its Held-by lines, and the reed-access sentence of the shuttle bullet in docs/overview.md agree with how every builder of the in-process reed engine (`reedengine.New` and `shuttleengines.InProcessReed`) and every other path to reed's server handles the tent mark?"
  - "Do the tent checks refuse any caller that runs on the host or has work to do inside a tent, and does each refusal message name what the caller was doing and the host shell as the way forward?"
---

The entries follow where round 1's findings clustered: the point at which a tent refusal takes effect, and the text that describes it.
