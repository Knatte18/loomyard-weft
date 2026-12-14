```yaml
lens: fix-consistency
outcome: reported
```

Task: check that the fixed decision record and support log still agree with their sibling decisions, criteria and cross-references (fix-consistency lens).

1. MEDIUM. Changed text: D4's new paragraph, "Once the farm holds a release, `lymfarm.previous` holds only the `lymfarm` of an earlier verified release", read against D5's migration sentence.
   Summary: the invariant is only enforced when the new farm swaps. It does not cover the migration path that F4's premise names, so the claim and D5 disagree.
   Evidence: D5 says a pre-change farm "is sent the release's `lymfarm` through the old update frames". That swap is made by the old code, which keeps the pre-change build as `lymfarm.previous` (`restorePrevious`, `internal/farmserve/update.go:482-495`). The new farm then takes its pin and the release (D4), so it holds a release while `previous` is still a non-release build. D4 has no step that removes such a `previous` when the farm first stores a release, so the start script's fallback over server and previous can still run it.

2. MEDIUM. Changed text: D4's new Bound line "A farm whose only release failed runs a build that is no verified release until a newer release arrives", and D5's new sentence on pre-change start scripts. Neither twin was changed.
   Summary: the Scope bullet "An end to every farm server swap, by the listener's update or by the start script, to a build that is no verified release" still promises an end to every such swap. The D5 heading "Only a verified, newer release changes the farm's server" does too. Both now contradict the two exceptions the fix states.
   Evidence: Scope "In" list, 5th bullet; the D5 heading; the D4 Bound's last line; the D5 sentence "the swap stays possible until every paired machine runs this build".

3. LOW. Changed text: D1, "When the release directory holds no release, as on a first signed deploy … reads the highest serial the farm's Hello names … With the release directory empty and no farm connected, it refuses to sign".
   Summary: D1 doesn't say what happens on the first signed deploy, which per the migration constraint and D5 meets a pre-change farm whose Hello carries no serials. It is unclear whether that counts as connected with no serial (sign) or as no usable farm (refuse).
   Evidence: D5, "A farm that speaks the protocol before this change is sent the release's `lymfarm` through the old update frames"; the migration constraint, "before Neve's first signed deploy"; D4, "The farm's Hello carries the serials…", which is new fields only.

4. LOW. Changed text: D1, "a plugin not installed there counts as matching, so a dev build or a later hand deploy holds none, and a skipped plugin does not".
   Summary: the "so" clause doesn't follow from the plugin clause. "a skipped plugin does not" has no clear verb: it might mean it doesn't hold none, or it doesn't count against.
   Evidence: the quoted sentence in D1.

5. LOW. Changed text: D7, "and otherwise leaves it to drain and returns without waiting; it then starts a listener on the new binary".
   Summary: "returns without waiting" followed by "it then starts" contradicts itself. It leaves open whether a second listener for the hub starts while the old one drains, which today's start never allows (`internal/gatecli/pair.go:543-551` waits in `awaitListenerDrain`).
   Evidence: the D7 text quoted above; `pair.go:543-551` as shown in context.

No throwaway repositories created. No further tool calls made.
