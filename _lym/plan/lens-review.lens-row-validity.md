```yaml
lens: row-validity
outcome: reported
```

Task: review the plan's test rows for whether each can reach its branch, would fail if the code were wrong, and is needed (row-validity lens).

1. **MEDIUM — Card 7, `TestViewActions_CheckTheirArgumentsAndKeepTheVerbsRefusal`, D9 "refused before any child runs".**
   The check that `runproc.Owners` lists no record for `no-such-run` would pass even if the code were wrong. `lister.list` deletes the record of any process that has ended (`internal/runproc/record.go:236-240`). A child started by mistake for a bad slug, refused at once by the verb, ends quickly and leaves no record either way. The waiting goroutine's `Remove` also deletes it.
   Proposed fix: pin "no child started" on something that lasts. Either assert that the 422 body is `checkAction`'s own text, which differs from the verb's refusal text, or add a tier0 table test of `checkAction` (unknown action, unknown slug, wrong ask, empty free text) that never reaches `runAction`.

2. **MEDIUM — Cards 8 and 9 tier1 tests, the "make the child refuse" step (Shared Decisions bullet 3).**
   The step leaves "a module file that does not load" and does not say what is in it. `writeHubWide` runs `checkHubModule` *inside* the commit, under the lock, so it captures the state after the test wrote the broken file. `newLoadFailure(before, after)` returns nil when both errors match (`internal/configcli/configcli.go:429-431`). So a file that parses but does not load does not make the write refuse. The refusal then depends on `write` or `validateHubFile` failing, and the card does not pin either.
   As written, `TestViewHeader_…` and `TestViewFarm_…` may see the child succeed, and the "refusal shown under the switch" checks would fail.
   Proposed fix: name content that makes `write` itself fail, such as bytes that do not parse as YAML, and state that the write refuses at the parse.

3. **MEDIUM — Card 10, `TestListHubs` row (D3 "rendered from its pushed records").**
   `seedHaltedRun` adds the pair locally (`hubforge.AddPair`). With the pair present, `pairteardown`'s listing reads the child status from the local pair, not from `OriginRunStatus`, so the row never reaches the pushed-records read.
   The card also does not say that `runfsm.Judge` still reads `Halted` for a run with `OwnedElsewhere` set. If it reads another state, the run gives no A1 item and the "actions disabled" check finds no item.
   Proposed fix: seed the owned-elsewhere run with no local pair and its records pushed from another clone, and state the state `Judge` gives such a run. Otherwise, assert only on the push age and the disabled title, and drop the "pushed records only" claim from the row.

4. **LOW — Card 11, `TestDevMode`, the last step.**
   "`startingState` of a server without dev mode drops it" repeats `TestRun`'s first subtest, which already seeds `{Path: "/hubs/dev", Dev: true}` and wants it dropped (`internal/hubview/run_test.go`, the `FreshServeRewrites…` subtest's previous state and `want`). Only the marking on `setHanded` is new; keep that half.

5. **LOW — Card 11, `TestDevMode` as a new top-level test.**
   Its POST-refusal and `/hubs` 204 checks fit `TestServer`'s `statuses` table, built over a second dev-mode `NewServer`. The template-reload check fits a subtest there. A new top-level test is justified only by the dev directory's setup.

6. **LOW — Card 7, the `Options.Replaced` seam.**
   The card states no meaning for a nil `Replaced`, but `watchServer` calls it at every wake. Every hand-built `Options` (in `runOptions` and any other test builder) must set it, or the loop panics.
   Proposed fix: state that nil reads as "not replaced", or that `Run` fills a default, as it does for `Setenv`.

7. **LOW — Card 2, `TestHubThrottle_…`, the `FarmMachinesOfHub` assertion.**
   The row wants `0broken-2222` listed for `/hubs/a`. That record is written only partway through the test (`farmthrottle_test.go:110`). The card must place the assertion after that write, or the expected set is wrong. It does not say where the assertion goes.

8. **LOW — Card 9, `TestServer` row `FarmPanel`.**
   The row only asserts a 200 status. "Whose panel says no farm machine is paired" is never checked, because `TestServer`'s `statuses` loop compares status codes only (`server_test.go:149-156`). The nil-`ReadFarm` branch's text goes unasserted.
   Proposed fix: assert the body text, or drop the claim.

Calls made:
- grep in `internal/configcli` for the hub-wide write route and lock: needed to know whether holding the board lock stalls a `lym config beam` child in the prime. It does: `selectedLayer` sends every module written in the prime to the hub file.
- read of `hubwide.go` 180-200 and 503-540: the write route and `writeHubWide`'s load check, which my context lacked.
- read of `newHubCommit` and `newLoadFailure`: confirms the commit runs under the board lock and that a matching pre-existing load failure is ignored.
- grep of the helpers the cards' tests name (`RecordParentAsk`, the latest-ask refusal, `SetOwners`, `CoalescePushBothAt`, the test files): to confirm they exist; my context had only the subagent summaries.
- read of `RecordParentAsk` and the `OriginRunStatus` call in `TestInstallRequiredSeams`: confirms card 7's two-open-asks setup reaches the "not the latest ask" refusal, and card 5's hook point.
