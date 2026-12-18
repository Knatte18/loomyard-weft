```yaml
lens: fix-consistency
outcome: reported
```

Lens: fix-consistency. I checked that the changed text agrees with its sibling decisions, criteria, cross-references and the support log.

**1. MEDIUM — the new D4 Bound claims more than the D4 Decision enforces.**
- Changed text: D4 Bound, "A subdirectory a session replaced with a link refuses that hub's later starts until the operator removes it from a host shell."
- What's wrong: the D4 Decision as rewritten only refuses a start when an `{agent_cache}` value "is a link, lies beneath a link or does not lie beneath `~/.cache/lym-agent/`". Both creation sites check "each `{agent_cache}` value component by component", so only the path components of a tent setting's value are checked.
- Evidence: a link a session plants deeper than any value, such as an entry inside `GOCACHE` or `NUGET_PACKAGES`, is on no checked path. Nothing in the Decision refuses it, so the Bound's "a subdirectory … refuses" does not follow.
- Why it matters: the deleted sentence ("one that resolves to a directory takes the tool's writes there, where the tent's grants still bound them") covered exactly that case, and nothing in D4 now does.

**2. LOW — D13's refusal now covers fixtures the D6 criterion moves its rows onto.**
- Changed text: the D13 criterion ("the fixture's other policies declare it"), read against the rewritten D6 criterion (new rows in `TestTentAccount`).
- What's wrong: under D13, the start's resolution refuses any copy that declares no `agent_cache`. The D13 criterion names only the policies of `TestRunner_StartsSessionsInTenter` as gaining the placeholder.
- Evidence: `TestTentAccount` stages `grants: "grants: {}\n"` and `declares`, and neither declares `agent_cache` (`internal/shuttleengine/tenter_test.go:738,790,795`). So the new D6 rows for a session and a code run, and every existing row there, would hit the D13 refusal unless those fixtures gain the placeholder too.

**3. LOW — support-log history lines contradict the record as now fixed.**
- Changed text: D5's dropped `env.keep` sentence and criterion; the dropped Open-risks `CARGO_HOME` line.
- What's wrong: the support log's round history still describes the reversed fixes as the current state.
- Evidence: `_lym/discussion/support-log.md:21` reads "Fixed: D5 lists them in `env.keep`, held to the rows by a tier-0 test", and `:37` reads "`CARGO_HOME` and cargo subcommands. Fixed: an Open risks line". Neither is true any more. The Q12 and Q13 ledger lines (`:76-77`) were updated, but these two were not.

I created no throwaway repositories.

Tool calls:
- grep of `_lym/discussion/support-log.md` for `env.keep`, `CARGO_HOME`, the Q12/Q13 lines and the other changed phrases: my context showed only that file's tail, so I could not tell whether its earlier lines repeat text the fix changed.
