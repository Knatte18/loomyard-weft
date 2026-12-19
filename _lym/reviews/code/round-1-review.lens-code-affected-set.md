```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: I checked what the three doc changes force outside the lines they touch. There are three findings: one BLOCKING, one MEDIUM, one LOW.

**Per change, the set found and whether it is covered**

1. **`docs/tenter-network.md` new bullet** (lines 116–118: 31 KB, 16 tunnels, "cuts every restore", about 2 KB per Claude Code session).
   - `internal/tenting/agentpolicy/grants.yaml:480` still ships `session_bytes: 16384`. The last ruling settles this, so it is covered.
   - The page's example block at `docs/tenter-network.md:48` (1048576) predates the diff and sits above 31 KB. Covered.
   - Dobby budget alert wording (`internal/dobbyengine/tenterbudget_test.go:109`, `doc.go:732`) is unchanged, and the bullet makes no claim about it. Covered.
   - tenter v0.13.1's `docs/network.md:301` says a write past `session_bytes` closes its tunnel and later untrusted tunnels are refused. This matches "cuts", read as the tunnels being cut.
   - `docs/research/tenting-dotnet-nuget-denied.md:111-114` records a tented restore and build that passed with one `api.nuget.org` connection and 2,566 bytes sent. That contradicts "every restore … opens 16 tunnels … about 31 KB". **Not covered** (finding 2).
   - `docs/research/tent-grants-by-tool-query.md:416-421` says "How many bytes a restore of one hub sends was not measured" and that the change is to measure under `mode: log`. The diff now supplies a restore figure, but that study's preamble and index entry are untouched. **Partly covered** (finding 3).
2. **`docs/research/trial-step3-rer-1b9c97-decisions.md` preamble `outcome`.**
   - `pattern/PATTERN-research-preamble.md` and the `docs/research/README.md` field definitions: `outcome` is "what was done because of the study, each item with its landing commit or slug". The new clause states a cause with no slug and no landing. **Not covered** (finding 1).
   - `cmd/lym/researchpreamble_test.go` checks shape and status only. The status stays `open` and the index entry still opens with `open`, so it is covered.
   - The body at lines 56–59 and 99–100 is left as it was, which the rule requires. Covered.
3. **`docs/research/README.md` index entry.**
   - It agrees with the preamble's new clause and still opens with `open`. Covered, apart from the same missing slug (finding 1).
4. **Commit messages and departures.**
   - `4456baa8d` claims "The policy now sets 1048576". `bdd61ed3f` takes that out and says so, and its `Root-Cause:` names the docs gap the net diff fills.
   - The range has no `Pattern-Departure:` or `Loosened-Check:` trailers.
   - The superseded claim stays in history; it cannot be amended and the next commit states the reversal. No finding.
5. **Declared PATTERN changes.** None declared and none in the diff. Covered.

**Findings**

1. **BLOCKING, design.** Location: `docs/research/trial-step3-rer-1b9c97-decisions.md:11` and `docs/research/README.md:419`.
   - The added `outcome` clause names neither a landing commit nor a slug.
   - The README's field definition (lines 27–29), which PATTERN-research-preamble points to with "The index defines each field", requires each outcome item to carry "its landing commit or slug".
   - It also states a finding rather than what was done because of the study.
   - Fix: name what this change did, with `tent-session-bytes-overrun`, in both places.
2. **MEDIUM, consistency.** Location: `docs/tenter-network.md:116-117`.
   - The bullet says every .NET restore opens 16 tunnels to `api.nuget.org` and sends about 31 KB, so any `session_bytes` below that "cuts every restore".
   - `docs/research/tenting-dotnet-nuget-denied.md:111-114` records a tented restore and build that passed with one `api.nuget.org` connection, 2,566 bytes sent and no refusal.
   - Fix: narrow the bullet to the case that was measured: the cs restores of 2026-12-18 in the proxy event log, with their cache state. Or reconcile it with that report.
3. **LOW, consistency.** Location: `docs/research/tent-grants-by-tool-query.md:418-421`.
   - That study names restore bytes as unmeasured and asks for them to be measured before budgets are set.
   - The diff now publishes a restore figure in `docs/tenter-network.md` but leaves that study's preamble and index entry unchanged.
   - If this counts as acting on the study, PATTERN-research-preamble asks for both to be updated in the same change.

I made no throwaway repositories.

**Tool calls**

1. Grep for `session_bytes`, `16384`, `api.nuget.org` and the task slug across `docs/` and `internal/tenting`: my context did not show the other docs that state the same figures.
2. Read `docs/research/tenting-dotnet-nuget-denied.md:100-125` with its preamble, and `docs/research/tent-grants-by-tool-query.md:410-425`: the grep pointed there and my context did not hold those spans.
