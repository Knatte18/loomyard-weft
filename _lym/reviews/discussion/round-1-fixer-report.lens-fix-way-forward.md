```yaml
lens: fix-way-forward
outcome: reported
```

Lens fix-way-forward: I checked that every refusal, next step, row and test the fix introduced can be reached and leads to progress.

**1. MEDIUM — D4 and D13 refusal rows sit in a test that cannot reach the refusal**
- Changed text:
  - D4 criterion: "one row pins the refusal of a link or outside value", placed in `TestForAgent`.
  - D13 criterion: "a row of `TestForAgent` beside `AnAccountDirWithoutTheLoginFileFailsAsAnOlderPolicy`".
- Summary: both decisions say "The check start refuses". The check start is `Confinement.Check` (`internal/tenting/tenting.go:739`), which is separate from `ForAgent` (`tenting.go:341`), and `TestForAgent` only calls `ForAgent`. As written, neither row can be reached.
- Evidence: the `TestForAgent` loop (`tenting_test.go:454-470`) builds one confinement through `ForAgent`. `AnAccountDirWithoutTheLoginFileFailsAsAnOlderPolicy` passes because that older-policy refusal lives in `ForAgent`.
- Way forward: either D4 and D13 move the refusal into the start's resolution (`ForAgent`), or the rows go to the check-start tests in `probe_test.go`.

**2. MEDIUM — the refusal on an early-deployed machine points the operator at a step D13 now forbids**
- Changed text: D13 Decision, "Once every machine that runs a hub with tenting on has the deploy ... the operator copies the shipped policy", next to the unchanged sentence "Until then the check start refuses a start whose approved copy declares no `agent_cache` placeholder, naming the copy and the approval as the way forward."
- Summary: a machine that deploys first refuses every tented start of the hub. Its refusal tells the operator to copy and approve. But D13 now says the copy must wait until the last machine has deployed, and a copy made early reaches every peer through the Bolt checkout and breaks the ones still on old lym. Followed as written, the refusal recreates the very multi-machine break F9 fixed.
- Fix direction: the refusal's way forward names the ordering, for example "after every machine running this hub has the deploy, copy ... and approve on each machine".

**3. LOW — D4's new link bound names no one who can remove the link**
- Changed text: D4 Bound, "A subdirectory a session replaced with a link fails that hub's later starts until it is removed."
- Summary: once every tented start of the hub fails, no session can remove the link, so only a host shell can. The bound names neither the actor nor the place, and there is no refusal message that names the path.
- Second problem: `MkdirAll` follows a link to an existing directory and succeeds, so "fails" holds only for a dangling link.

**4. LOW — D4's "two hubs differ" row cannot be built in the table as it is**
- Changed text: D4 criterion, "One row replaces `CreatesTheGoCachesTheEnvNames` and pins the `${agent_cache}` value, its creation and that two hubs differ".
- Summary: each `TestForAgent` row builds exactly one hub (`hub, bolt := boltWith(t, tt.grants)`, `tenting_test.go:456`). Comparing two hubs needs a new table field or a second `ForAgent` call, and the criterion names neither.

**5. LOW — D6's pane-line PATH row tests the writing, not the link resolution**
- Changed text: D6 criterion, the rows of `TestConfinement_Line` (the pane line).
- Summary: `LineWithEnv` receives a `Confinement` that has already been built. The link resolution for a session's pane line happens where the session's `tentPath` is built in `internal/shuttleengine/tentaccount.go`, not in `LineWithEnv`. So a `TestConfinement_Line` row can only pin that the value is written in place of `"$PATH"`.
- What is missing: a session-start row that pins the pane line's link resolution.

**6. LOW — D9's new Bound says the run "halts for the operator", which nothing in the record supports**
- Changed text: D9 Bound, "is refused and halts for the operator, who raises the budget from a host shell".
- Summary: D9 says a refused download shows as a budget event sent to the orch. A refused restore fails the build or gate; nothing in the record marks it as a halt that waits for the operator.
- Second gap: raising a budget means editing `_tenter/grants.yaml` and approving it again on each machine (D13). The way forward leaves both steps out.

Tool calls:
- Grep of `tenting.go` for the `ForAgent` and `Check` definitions, plus a read of the `TestForAgent` loop at `tenting_test.go:454-470`. My context held the row names and the `refusedStart`/check plumbing, but not whether `TestForAgent` reaches the check start or how many hubs a row builds.

I created no throwaway repositories.
