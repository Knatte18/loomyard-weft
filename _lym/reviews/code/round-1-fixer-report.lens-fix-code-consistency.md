```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the round-1 fix change set against its surroundings and the sets each finding covers.

Findings whose set I left unchecked: none.

1. **MEDIUM. F7's change (`internal/shuttleengine/doc.go`, dropping "as off Linux"): the same stale claim remains elsewhere.**
   Off Linux is state n/a, so sessions start with no warning and code steps run untented with no error. These sites still say otherwise:
   - `docs/overview.md:842`: "With the switch on and no lym binary to run tenter, as off Linux, the session starts without tenter and the launch logs a warning"
   - `docs/overview.md:852-853`: "as off Linux, or a start tenter refuses, such a step fails"
   - `docs/overview.md:1271`: "with no tenter to run, as off Linux, … the call refuses"
   - `internal/gatecli/doc.go:25`: "The call refuses … when the switch is on and no tenter runs, off Linux included."

2. **MEDIUM. F8's change (`internal/beamcli/doc.go`, now "while tenting is on"): its twin in `docs/overview.md` still keys on the raw switch.**
   Lines 1083, 1085 and 1088 say "While `shuttle.tenting` is on, the prime's dobby" reads the policy, renews logins and sends budget events. The dobby's upkeep now gates on state on. The n/a paragraph at lines 801-804 covers only sessions and code runs.

3. **LOW. F9's change (`internal/creelengine/doc.go`, now "while the hub's tenting is on or cannot be read"): two twins were left.**
   - `internal/creelengine/server.go:311`: "That holds while the hub's tenting switch is on or cannot be read."
   - `internal/creelcli/doc.go:106`: "while the hub's switch is on or cannot be read."

4. **LOW. F3, F8 and F9's set (docs saying the raw switch starts tenter) has further members.**
   - `internal/claudecli/doc.go:41-42`: "While `shuttle.tenting` is on … the session starts under `lym tenter run`". `operatorLaunchInTenter` gates on state on (`machine.go:338`).
   - `internal/gatecli/doc.go:13`: "While `shuttle.tenting` is on, each tier command … runs inside tenter."
   - `internal/hardencli/doc.go:18`: "runs inside tenter while `shuttle.tenting` is on."

Throwaway repositories: none.

Tool calls:
1. grep for raw-switch wording across code, docs and patterns: the set of sites behind F3, F6, F8, F9 and F10 was not in context.
2. grep for Landlock and "not enforced": F2's set was not in context, and no member was left.
3. grep for "off Linux" and the tenting write sites: F4's and F7's sets were not in context.
4. awk and grep over `docs/overview.md`, `claudecli/doc.go`, `gatecli/doc.go` and `claudecli/machine.go`: the surrounding text of the hits was not in context.
