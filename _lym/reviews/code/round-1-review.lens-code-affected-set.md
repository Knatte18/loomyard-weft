```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change in the diff, I list what outside it reads or describes that change, and whether the diff leaves it right.

**Affected set, per change**

1. **New verb `lym peer slots` (`internal/peercli/slots.go`, `cli.go`)**
   - Peer group registration and help (`cli.go`): covered.
   - Package doc's verb list and its `# Granting verbs` section (`internal/peercli/doc.go`): covered.
   - `docs/overview.md:423`: covered.
   - `docs/gate-farm.md` slot section (796–817) and the approve section (205–207): covered. Finding 2 covers the conditions in 205–207.
   - `pattern/PATTERN-peer-join.md`, operator's-yes bullets and its "Held by" line: covered. The added `TestPeerVerbs` slots rows and subtest exist.
   - The `PATTERN.md:56` summary is still accurate, since `slots` approves nothing.
   - `internal/shellguard/rows.go` peer-grant row (837–846): `slots` is left out on purpose, and `summary.md` records why. The board entry needs that, because the orch runs the verb over the admin link. The row's steer text is now inaccurate: finding 1.
   - `internal/shellguard/doc.go:121` names approve and serve on only. That was already incomplete before this diff (it misses keep-off) and the diff does not touch the row, so it is not raised.
   - `docs/gate-farm.md:177` lists the verbs that need no root step. `slots` is missing from the list, but the sentence stays true, so it is not raised.

2. **`peerengine.SetSlots` (`lymnet/peerengine/record.go`)**
   - Caller `runSlots`: covered.
   - Engine test `TestPolicyFileFollowsEveryChange`, subtest renamed: covered.
   - `lymnet/peerengine/doc.go` and the `record.go` file header: covered.
   - The policy file shape is unchanged (it is written through `writePolicy`), so its readers in `farmserve` see nothing new.

3. **`pool_note` text now names `lym peer slots` (`verbs.go`, new `poolNote`)**
   - The only test assertion is the substring `sum to` (`cli_test.go:214`, and the earlier approve case at `cli_test.go:333`). Covered.
   - The `docs/gate-farm.md` slot section describes the note: covered.
   - No other file holds the old wording `lym peer approve <machine> --slots <n>`; a grep for it found nothing.

4. **The no-terminal refusal from `approve` now names `slots` (`slotsOnlyWayForward`)**
   - Approve's doc comment, `cli.go` Long, the `doc.go` section, `docs/gate-farm.md:206-207` and the `cli_test.go:662-666` assertion: all present.
   - The described conditions are incomplete: finding 2.

5. **Approve messages elsewhere in the code that still route a cap change through `--slots`**
   - `farmserve/link.go:418`, `entry.go:148`, `peers.go:99`, `provision.go:324`, `gatecli/farmlacking.go:62`, `farmpeer.go:179`, `gateslot/config.go:459`.
   - Each one concerns an offer, a hub change or the retired key, not a change of the cap alone, so each stays correct.

6. **Commit messages and PATTERN declarations**
   - No `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer is in the range, and none is needed.
   - The directive declares no PATTERN changes. The one background edit (`PATTERN-peer-join.md`) matches the code.

**Findings**

1. **LOW · consistency · `internal/shellguard/rows.go:403`**
   - The peer-grant steer says every "lym peer verb that changes which work this machine takes or hands out is refused here".
   - `lym peer slots` is now such a verb by its own refusal text: `refuseGrant`, `verbs.go:48-52`, says "this verb changes which work this machine takes or hands out".
   - `doc.go` also lists it as a granting verb, and it is deliberately not in the row (`rows.go:846`). So the steer, shown to agents, overstates what the guard refuses.
   - Evidence: `rows.go:403-404` and `:846`; `internal/peercli/doc.go` granting section in the diff; `summary.md:29-31`.
   - Fix: reword the steer and the row comment (`rows.go:837`) so they name the verbs the row refuses, or say that `slots` is left to its own strand and tent refusal.

2. **LOW · consistency · `docs/gate-farm.md:206`, also `internal/peercli/doc.go` (lines added after 252) and `internal/peercli/cli.go` approve Long**
   - All three say the no-terminal refusal names `lym peer slots` when the peer is approved, has no offer pending, and `--hubs` is left out or names the accepted hubs.
   - `slotsOnlyWayForward` (`approve.go:194` and `:213`) also leaves the pointer out when `--offer` is given, or when `--slots` equals the cap the peer already holds. The doc comment and `summary.md:17-19` state both conditions; the user-facing texts do not.
   - Fix: add "with no `--offer` token, and `--slots` left out or differing from the cap held" to the three texts.

**Tool calls**
- Grep for the old pool-note wording, plus reads of `gateslot/config.go:450-465` and `farmserve/link.go:410-422`: the manifest had only grep hits for these lines, not the text needed to judge whether they still hold.
- Read of the `cli.go` peer group Long, plus a search for stencils and docs that mention `lym peer`: needed to check for a verb list outside the manifest.
- Grep of the docs and `shellguard/doc.go` for granting-verb lists: needed to find docs that enumerate the granting verbs.

I created no throwaway repositories.
