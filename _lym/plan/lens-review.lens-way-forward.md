```yaml
lens: way-forward
outcome: reported
```

Way-forward lens on the plan: for each refusal, stop or recovery a card adds, does the next step it names succeed from the state the refusal leaves.

**Findings**

1. MEDIUM. Card 10, reed `remove --detach`. The tented refusal breaks lym's own self-removal lines, and their next step cannot run where those lines run.
   - Lines affected: `internal/shuttleengine/open.go:115` builds every `lym shuttle open` session's exit line as `lym reed remove --name $LYM_STRAND_NAME --detach`. `internal/loomcli/driverprompt.go:160` gives the LLM driver the teardown `lym reed remove --name driver --detach`.
   - Both run inside the tented session. Card 10 refuses `--detach` there through `NoBrokerRequest`, naming the host shell. A self-removal is also outside D4's scope, since no strand is its own starter.
   - Nothing in the session's own pane can take the host-shell step, so the strand stays as a dead pane, and no card says what clears it. For the driver, the next `lym loom start` removes a dead driver strand. For an open session's strand, nothing does.
   - Fix: card 10 should name what clears a tented strand's self-removal, for example the orch's brokered `end`, which D4 admits for a strand of a run the orch parents. Or it should state the dead-pane outcome and its cleanup. It should also list the two composed lines as covered.

2. MEDIUM. Card 10, orch `status` with a live strand and a dead watcher. Inside a tent the verb now fails as a whole, and the next step it names cannot succeed from the tent.
   - `wireTented` sets `spawnWatcher` to return `NoBrokerRequest`. `statusCmd` then takes its failure branch (`internal/orchcli/status.go:232`): no envelope, exit 1, and the text "way forward: run `lym beam start`".
   - The card says that step is "now named as a host-shell step", but `orchCLI.statusCmd` is only under `**Uses:**`, so the text stays as it is. The message then carries two ways forward, and one of them, `lym beam start` run in the tent, reaches reed inline from beamcli. That site is outside this part's packages, and card 11's note does not list it.
   - The tented orch loses its health check whenever its watcher dies.
   - Fix: inside a tent, treat the refused restart the way `errStartLockHeld` is treated. Report the envelope with `watcher_restarted: false` and a hint naming `lym beam start` from a host shell, with `statusCmd` moved to `**Edit:**`.

3. LOW. Card 10, `brokeredStrandOps.RemoveStrand`, and card 2, brokered `StopStrand` and `Run.Stop`. A GUID missing from the broker's listing gets no stated error and no next step.
   - Both look the strand's name up in the scoped listing before they send `end`. A strand outside the caller's scope, or one already gone, is never listed, so the broker never sees the request.
   - That contradicts card 10's claim that "a remove the broker refuses for scope … comes back as the broker's refusal naming the scope rule".
   - Fix: name the local error, which should say the strand is outside the caller's scope or gone, with `lym reed status` to see the scope and the host shell for anything outside it.

4. LOW. Card 10, `remove --recursive`. Its only way forward is the host shell, although the tented caller can reach the same result itself by removing each child it started, one `lym reed remove <guid>` at a time.
   - Fix: name the per-strand removes as the in-tent next step, besides the host shell.

Every other refusal's next step can succeed from the state it leaves. That covers reed's pre-run refusals, area's two verbs, orch's `watch`, `move-account` and `remote-control-on`, and the refusals and recovery steps of cards 1, 2, 5, 6, 7 and 8.

Tool calls:
- grep for `reed remove` in non-test code and specs: to find composed lines and way forwards that send a tented session to the verb card 10 now refuses. The exploration had not searched callers of the verb.
- grep for the callers of `startAccountMove` and `startAccountCheck`: to check whether a tented hook reaches `move-account`, which card 10 refuses. The exploration had not read `moveaccount.go`.
