```yaml
lens: walkthrough
outcome: reported
```

Walkthrough lens: I ran each decision's mechanism end to end on one concrete case.

**Findings**

1. **BLOCKING — D10 (tenting switch).** The switch writes `shuttle.tenting` with `lym config shuttle --set` in the prime, and configengine refuses that write.
   - Evidence: `internal/configengine/doc.go` says that `ValidateWorktree` "refuses there a key classified … CategoryConfinement" and that "A [CategoryConfinement] key is therefore set only in the hub's default layer".
   - `shuttle.tenting` is classed `CategoryConfinement` in `internal/shuttleengine/config.go`, and `shuttle` is a per-worktree module. A `--set` in the prime targets the prime worktree's layer.
   - Case: the operator clicks `off`, the child is refused, and the switch never changes. The decision has to name the verb or layer that writes the hub's default layer.

2. **MEDIUM — D9 (actions as child processes).** The record assumes the run verbs work from a detached server child with no strand, and nobody checked.
   - Case: an A1 `resume` on run X runs `lym loom resume` in X's worktree from `lym view serve`, which has no TMUX and no strand environment.
   - The exploration found that `lym loom` "depends on a driver strand (`reedengine`), so a resume wakes a live strand". It also found the settling verbs are bound to the shared `loomCLI` state.
   - No one checked whether `resume`, `parent-review answer` (which may require the parent strand) or `decision add` (which records `by`) accept a caller with no strand.
   - This is a deferred research fact the design rests on: the claim "the actions are the operator's own, carrying no strand name" is unproven for each verb in the table.

3. **MEDIUM — D8 (farm switch).** Turning the farm on again has no placement to return to.
   - Case: the placement is `farm-first`. Switching off writes `beam.gate_host: local`, so the picker now reads `local` from the setting. Switching on has no remembered `auto` or `farm-first` to write.
   - The spec says "or on again, to the placement the picker shows", but under D8 the picker shows the setting, which is now `local`.
   - The fix is either a stored previous value or a picker value that the off write keeps.

4. **MEDIUM — D6 and D7 (waiting runs).** D7 has no input for a local run that is still waiting.
   - D7 says "A run still waiting for a slot shows its wait".
   - D6's sources are slot holders, the listener state record and run records. Local waiters sit in the gate slot pool's `queue/` tickets, which D6 never reads, so a locally waiting run never reaches the panel.
   - Farm waiters are covered: `QueueReport.Queued` sits in the listener record, which has a `Queue *farmwire.QueueReport` field.

5. **MEDIUM — D6 (farm rows).** The listener record has no per-run rows, and the farm's queue report can list one run twice.
   - The listener record's `ActiveRuns` is a count ("how many runs the listener relays"), not a list of runs. The farm rows must come from the record's `Queue` field, its last `QueueReport`.
   - The farm serves several hubs of this machine, so hub A's report also holds hub B's run, shown without its name. Hub B's own report holds the same run with its name.
   - Gathering across all hubs would show that run twice, once as anonymous. The record states no rule to merge or drop these.
   - `QueueHolder` also carries no host. The host has to come from the record's connected farm, and the record doesn't say so.

6. **MEDIUM — D3 and D4 (hubs missing from the machine record).** Some hubs `lym view open` runs from can never get a page.
   - Case: `lym view open` in hub A, whose creel daemon never ran on this machine.
   - D3 says such a hub "is not listed", and D4 redirects `/` to `/h/<A>/…`. That shortname is unknown to the server, so the page cannot be served.
   - `lym board open` under D12 inherits the same failure.
   - The record has to say what `open` does then: register the hub, or refuse with a way forward.

7. **MEDIUM — D15 (part order) and D4 (shipped layouts).** Part 1 ships a template that refuses itself.
   - D4's shipped template carries the Runs, Board and Cost layouts, and the validation refuses an unknown panel.
   - In part 1 the panels of `runs`, `board` and `cost-*` do not exist yet, so the shipped template is refused. Each part has to ship only the layouts whose panels exist.
   - H1's links to the filtered run list also lead nowhere until part 2.

8. **MEDIUM — D1 (lifecycle).** Every deploy leaves an open tab dead.
   - Case: a deploy on Neve replaces the binary, and the server exits as designed.
   - The open tab's polls then fail, and nothing restarts the server until the operator runs `lym view open` again.
   - The board server could afford this because it was opened on demand. A live view meant to stay open needs either a restart path (re-exec as dobby does, or a relaunch) or a page that says the server ended and how to reopen it.

9. **LOW — D2 (trust bound).** Cookies are not isolated by port.
   - A `SameSite=Strict` cookie for `127.0.0.1` goes with the browser's requests to any port on 127.0.0.1, since a site ignores ports.
   - A server another local user runs on another loopback port gets the token when the operator's browser visits it.
   - The bound "no other local user … can" is broken in that case. Scoping the cookie by name and path does not help; the record should state the bound as it really is.

10. **LOW — D11 (A5).** Each inbox refresh may spawn a GitHub query.
    - Reading A5 by running `lym beam pr status` per hub every five seconds spawns a child per hub per refresh. If the verb queries GitHub, that is a query every five seconds.
    - The record states no cache or bound.

11. **LOW — D11 (autonomy level).** A beam's run may be judged at the wrong autonomy level.
    - D11 says A1 uses "the hub's autonomy level", but a beam's run is settled at that beam's `beam.autonomy`. For such a run, A1 and A2 could split wrong.

12. **LOW — D3 and D13 (other machine's runs).** The record never says how the view reads another machine's pushed records.
    - "Shows its pushed records only" names no reader. Pushed records live under origin's records refs, and reading them is a git read limited by PATTERN-fabric-boundary.

**Per decision**

| Decision | Case used | Purpose met |
|---|---|---|
| D1 | deploy while a tab is open | partly (finding 8) |
| D2 | `open`, then `/auth`, cookie, POST | yes, bound overstated (finding 9) |
| D3 | hub B in the record; hub A not in it | partly (finding 6) |
| D4 | hub with no `view.yaml`, part-1 template | partly (finding 7) |
| D5 | hub with one halted run and one running run | yes |
| D6 | local holder, farm run of hub A on a farm shared with hub B, record 1 h old | partly (findings 4, 5) |
| D7 | local holder with tier and gate key, which the chooser's median of tier and gate key reads; farm holder's `ExpectedSeconds` | yes for running runs, not for local waiters |
| D8 | off, then on | no (finding 3) |
| D9 | resume from the server child | unverified (finding 2) |
| D10 | autonomy click works; tenting click is refused | no for tenting (finding 1) |
| D11 | A1 versus A2 split | yes, beam level aside (finding 11) |
| D12 | edit on hub B's board in process | yes, open path aside (finding 6) |
| D13 | R5 for a run of this machine | yes; other machine's run unspecified (finding 12) |
| D14 | template edited in `--dev` mode | yes |
| D15 | part 1 alone | no as written (finding 7) |
| D16, D17 | prose | yes |

**Calls made**

- grep for `ActiveRuns` and the `ActiveRun` type in `internal/farmlisten`: to learn whether the listener record holds per-run rows, which my context lacked.
- grep for "median" in `internal/gatecli/farmchoice.go`: to find where the local expected time comes from, which my context lacked.
- grep for `CategoryConfinement` in `internal/configengine` and `configcli`: to check whether a confinement key accepts `--set` in a worktree, which my context lacked.
- grep for `ChooseMachine`, `ExpectedSeconds` assignments and the listener state's queue field: to trace what feeds the expected seconds and the farm queue in the record.
- grep of the median and run-time lines in `internal/gateslot/chooser.go`: to confirm the median keys on tier and gate key per host.
