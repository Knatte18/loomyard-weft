```yaml
lens: fix-proposal
outcome: reported
```

I checked the proposals the fix carried out for R2-F1, F3, F5, F6, F7 and F8, plus the F2 mark site and F4's option (b).

**1. MEDIUM — R2-F6, D4: the link check has no starting point, so it can refuse every start on some machines.**
- Changed text: "Both creation sites … check each `{agent_cache}` value component by component without following links, and create nothing beneath a link or outside `~/.cache/lym-agent/`."
- Problem: the text does not say which component the walk starts from. Started from `/`, it refuses every tented start on a machine where `/home`, the home or `~/.cache` is a link to a directory. One example is a distribution whose `/home` links to `/var/home`.
- Fix: name the walk's start. It should check only the components beneath the resolved `~/.cache/lym-agent/` root.
- Evidence: `ls -ld /home ~ ~/.cache` shows none of these is a link on this machine, so nothing here would reveal the defect. The same unstated start applies to the resolution's refusal "lies beneath a link".

**2. MEDIUM — R2-F7, D10: the new way forward goes against D10's own Bound.**
- Changed text: "It also recognises tenter's line `tenter: &lt;layer&gt; was enforced when config &lt;dir&gt; was approved and is missing now` … and replaces its way forward with the same one."
- Problem: `approval.Check` gives this line whether or not the copy sets `required` (tenter v0.13.0 `internal/approval/check.go:55-63` loops over `now.Missing()` with no `required` test). D10's Bound says a copy approved without `required: true` starts without the missing layer and lym does not refuse it.
- Case: on such a copy, a layer is lost. lym now tells the operator only to turn `shuttle.tenting` off or restore the layer. It drops the re-approval, which is the route the Bound allows.
- Fix: D10 should keep the approval way forward beside the new one for this line, or make the replacement apply only to a copy that sets `required: true`.

**3. LOW — R2-F1, D5: the precedence site reaches env lists beyond the session settings.**
- Changed text: "it drops from the env list it passes to `Confinement.LineWithEnv` every name a tent setting sets".
- Problem: a gate tier run's own `inside` entries also go through `LineWithEnv` (`internal/gaterun/child_unix.go:37`), as does the gate config's tier `env`. A hub that sets a tent-block variable, such as `GOCACHE`, in a tier's env would have it overridden inside the tent with no notice. The rule as stated covers only session settings.
- Fix: say whether the rule covers an explicit tier env too, or narrow it to the session settings that `hubgeom.EnvEntries` gives.
- Evidence: a grep of `internal/gatecli`, `internal/gaterun` and `languages.yaml` finds no current tier env that sets one of these variables. So this is latent, not live.

Further tool calls:
- `ls -ld /home ~ ~/.cache` and `readlink`: to check whether the home path contains a link. My context did not have the filesystem layout.
- A grep for the cache variables in `gatecli`, `gaterun` and `languages.yaml`: to check whether any tier env sets a tent-block variable. My context had not grepped those packages.

I created no throwaway repositories.
