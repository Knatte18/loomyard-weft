```yaml
lens: fix-code-correctness
outcome: reported
```

Task: correctness check of the code the fix changed (lens fix-code-correctness).

**LOW**: `internal/gatecli/redfirstcheckout.go`, `checkoutReachRefusal` refusal text.
- **Summary:** outside a hub, the way forward names a step that doesn't apply.
- **Evidence:** with no Bolt checkout, `tenting.ForAgent` leaves `ConfigDir` empty, so tenter looks for its config from the start's directory. In the base's checkout, which holds no `.git`, that means `_tenter` inside the temp checkout itself. The probe is right to refuse there, since the tier runs start the same way. The message still says "grant that root in the hub's _tenter policy" and "`tenter approve` in the start's worktree", and neither step exists for a plain worktree. This applies only to red-first in a plain git worktree with `shuttle.tenting` on.

Otherwise the code holds:
- **Signatures:** every caller of `NewShellChild` and `gateSetEnvNames` agrees with the new signatures.
- **Narrowed steps:** `runCommandStep` takes each narrowed step's own tier env.
- **Variable expansion:** `confinedEnv` picks only names present in the command's environment, so every `NAME="$NAME"` expands to the gate's value.
- **Test:** `TestConfinedShellsGetTheGatesVariables` was seen failing on both the tier path and the build path with `confinedEnv` broken.
- **Probe:** `checkoutProbeLine` fails on a missing read or write grant. The `/dev/null` it redirects to is granted by tenter's policy templates.

Tool calls:
1. I grepped tenter's source and templates for `/dev/null` grants (and listed the hub's `_tenter`), because my context didn't show whether the probe's redirect is permitted.
