```yaml
lens: fix-consistency
outcome: reported
```

fix-consistency: I checked whether the round-3 changes agree with the sibling decisions, criteria and PATTERN lines they touch.

no findings

What I checked:
- **D3 against its siblings.** D3's new third stand-in and the release tests it keeps in lym agree with the rest of the record:
  - D4 now gives the starter package the job stand-in's commands.
  - D5 now keeps the release tests in lym with `lymbin`, and still lets lym's tests import the module's test support.
  - The D3 criteria now say "through the stand-ins" and add the `tier0` language and kind-list test.
  - The D16 criterion now runs in lym with `lymbin`.
  - The `PATTERN-test-stand-ins` line now reads "stand-ins for lym".
  - `PATTERN-network-module`'s "its two interfaces" still holds, since the language facts are data, not an interface.
  - The D5 criterion's ban on module tests that build `lym` agrees with the release tests staying in lym.
- **`releasekit` against D3.** Its `Machine` probes through `lymrelease.RunProbe` with a `lym` path the caller hands in. Moving its farm part into the module's plain test-support package therefore conflicts neither with the `os/exec` ban nor with lym's release tests passing a `lym` built by `lymbin`.
- **`farmkit` against D4.** `farmkit` starts no `os/exec` process and does not drive the job stand-in. Putting the job stand-in in the starter package therefore breaks neither D7's rule against importing the starter package nor D4's `os/exec` ban.
- **D8's key-change rule against its siblings.** It agrees with the forward recheck in the same decision: new ports for every hub make the old key's `forward` end. It also agrees with:
  - D12's Bound, which keeps an offer with other keys pending until a new approval;
  - D13's `--offer` path, which the general "an approval that changes" wording covers;
  - D8's own Bound;
  - the D8/D9 criterion, which now has the new-key row.

Tool calls:
- One grep of `internal/testkit/farmkit/farmkit.go` and `internal/testkit/releasekit/releasekit.go` for `os/exec`, `lymbin`, probe and exported functions. My context did not hold either file, and the D4/D5 placement of the job stand-in and the release support depends on them.

Throwaway repositories created: none.
