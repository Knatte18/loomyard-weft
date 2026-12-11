```yaml
lens: fix-consistency
outcome: reported
```

Task: check the fixer's change set for agreement with sibling cards, decisions and cross-references (lens fix-consistency).

Findings:

1. **MEDIUM** — card 8's Intent states a stale premise on `loom-resume`, and its opening line is stale too.
   - Changed text: card 8 `loom-resume` line, "it replays nothing, since the driver's record binds a live pane (card 6)". Card 8's `Uses` also still lists `plan:internal/shuttleengine#Runner.RelaunchUnderAccount`, `ReplayStrand` and `Runner.Attach`.
   - Card 7's `spawnRunner` writes `agentname.StrandNameEnv` for every kind, but card 8 never says that `loom-resume` types into a live pane rather than relaunching one. The stale Shared Decision named "Every relaunch kind targets a held or unbound strand" is rewritten, but the overview's Card Index line 2 still says "reed's end and relaunch take the pane from the identity record". That line is fine.
   - The real inconsistency is in the card 8 text "A relaunch refused because its target is unknown, or because its record binds a live pane, which `Decide` cannot see for reed.json's strands".
     - The clause "which `Decide` cannot see for reed.json's strands" is garbled.
     - Card 6's `Decide` now sees record bindings through `Facts.Panes`.
     - The only thing it cannot see is a reed.json strand that has no record.
   - Evidence: card 6 `Decide` rules for `replay` and `account`; card 8's last Intent paragraph.

2. **MEDIUM** — card 6's `Decide` and `Place` use `Facts.Panes`, but `Place` takes `panes` as a separate argument and card 7 never says which panes feed it. The `Place` rows hold, but `Facts.Panes` and `Place`'s `panes` argument are two copies of the same list. Card 7 step 1 reads `Bindings`, and step 4 now says `Facts` takes "the live panes `Bindings` answers", so the two do agree. The remaining gap is that `Facts.Panes` carries `Pane` values (id and pid), while card 2's `Bindings` answers `[]PaneBinding`. Card 7 converts to `Record` and `Pane` for `Place` but not for `Panes`.
   - Evidence: card 6 `Facts` line vs card 2 `ServerPanes.Bindings` and card 7 step 4.

3. **MEDIUM** — card 7's `Serve` step 4 sets `Program` from "the peer's claim", and card 4's `BrokerPeer.Program` is the validated claim string. Card 6's `Facts.Program` is documented as "the request carries a program claim" (a bool). Decide refuses off Linux and refuses a claim on any request. `BrokerPeer.Program` is a string, so card 7's conversion to a bool is unstated. This is minor, but the types disagree between cards 4, 6 and 7.
   - Evidence: card 4 `BrokerPeer`, card 6 `Facts`, card 7 step 4.

4. **LOW** — card 10's `Uses` lists `internal/beamcli#startCreelDaemon` and `internal/configengine#Set`. Both are test helpers or functions in test code of an Edit target, so they are harmless. But `Uses` lacks `plan:internal/creelcli#ErrDaemonNotSpawnedUnderTest`, which a card Create covers. No edit is needed. Not a finding.

5. **LOW** — the overview's `Pure core, thin shell` line now says Decide holds "every rule of D2 to D5". The orch's run-wide `end` is a rule that card 6 holds. Card 7's `end` carries out an action whose strand list comes from `Decide`. These agree.

6. **LOW** — card 6's `ImpactSummary`, `doc.go` line and `Create` list still read "the request set". `Request.All` is added in Types, and card 6's `doc.go` line "the request set, the placement..." covers it. No stale text.

7. **MEDIUM** — card 3's Intent claims a way forward naming "the running lym binary's path not resolving". Cards 6 and 8 say the same. The overview's "No tenter found" matches. But card 3's refusal for a required tenter also fires for a `RevivalWrapRequiringTenter` revival, which only card 8 reaches. No inconsistency here.

8. **LOW** — card 8's `After` now lists `5-webster-run-deps`. Card 5 has no `After`, which is fine. Card 8's `Uses` lists `plan:internal/webstercli#RunAndSync`, which card 5 creates. This agrees.

9. **LOW** — card 1 now lists `cmd/lym#fileLengthRatchet` under Edit and a new file `internal/reedengine/resumelaunch.go`. `launchPlannedStrandsLocked` is created, but the `resumelaunch.go` path is not listed as a Create path. The validator passed, so the plan's rule is met, but a new-file Create path is the stated convention for new files ("keep a new test file as a Create path"). It applies to test files only.

10. **MEDIUM** — card 2 says `recordPaneLocked`, the pane-list branches and `ReplayStrand` "live in `internal/reedengine/identity.go`". Card 1 puts `restoreRecordBindingsLocked` there too, and `identity.go` has little else to hold. `identity.go` is 265 lines, so it fits. But card 2's `Edit` list targets `reclaimDeadNameLocked` in `strand.go`, and card 1 also edits it, with the restore call placed before the liveness check. Card 2's record-pane kill edit sits after it. Neither card states the order, but the two edits touch different lines of one function, so they compose.

Net: findings 1 to 3 are the only ones to act on.

Tool calls: none made; my context already held every file.
