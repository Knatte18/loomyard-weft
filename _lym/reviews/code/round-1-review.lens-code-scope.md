```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, tracing the committed diff to the board goal, its "Changes to D2" and the "Added after Discussion" entries.

**Changes to decisions**

| Change | Traces to |
|---|---|
| `argsarity`, `help`, `envelope`, `removefields` and `verbdecisions` tests deleted | Goal (Part F1, Goes list) |
| `cli_refusals_test.go` deleted | Goal (Goes list), but falls short of Changes to D2 item 2 (finding 3) |
| `TestStartDobbiesThroughBeamStart` deleted | Goal (Goes list) |
| `TestHibernateDaemonLive` and its export helper deleted, two file headers edited | Goal (Goes list), but see finding 2; the helper and headers are forced |
| `TestRemoveVerdict` deleted | Goal (verb-decision tests), partly folded into `TestRemover` |
| `TestRemover` trimmed to 5 rows, fake `settle` dropped | Goal, but see finding 1; the extra diverged-branch row traces to D2's keep clause and is named with its risk |
| `TestChangeAnchor` trimmed: 13 refusals, 2 foreign-owner admissions, standing record starts no dobby | Goal (kept list) |
| `TestChangeAnchor` wait and order case kept beyond the list | D2's keep clause, named with its risk |
| `anchorFake` fields removed | Forced; no kept test sets a removed field |
| `TestSandboxedRoleGuard` without help and no-parent cases | Goal |
| Same test without repeated reader forms and refusal wording | D2 (rows that vary wording or repeat an outcome go) |

No change is untraced, so there is no unrequested scope.

**Decisions to changes**

| Decision | Built by |
|---|---|
| Goal, "Takes": tier0 rows of the kept table and tier0 Goes list | All changes above; hub flows are untouched, as asked |
| Goal, "Delivers": the named guards and nothing else | Built; the two extra cases are named in the change description |
| Goal, "Exports": no production symbol | Built; no production file changed |
| Changes to D2, item 1 (record or run state written wrong) | Built except finding 1 |
| Changes to D2, item 2 (a refusal judged per verb; fake fields) | Partly built: findings 2 and 3; the fake-field half is met |
| Added: approved, waits for the fault study | A wait, nothing to build |
| Added: ten parts | F1 stays its own part; nothing to build |
| Added: D12 measurement calls, Changes to D2 apply | Calls ran at 16:51:36 and 16:55:06 and figures are stated; the second half is as in items 1 and 2 |

**Findings**

1. **MEDIUM, `design`**, `internal/fabriccli/remove_test.go:39` (`TestRemover` table)
   - Summary: no kept test drives an `ended` verdict through `lym fabric remove`, neither from the reconcile report nor from a local `done` reading.
   - Evidence: `remove.go:96` sends `ended` to the local removal, and `remove.go:152` and `:163` produce that verdict. The help text in `fabric.go` promises such a run "no archive tag, no remote branch step and no board write".
   - Break: if `EntryEnded` drops out of either place, an ended run gets the ordinary removal with `--remote`. It then takes the board and origin steps the verb rules out, which is item 1's risk. The kept rows cover `owned_elsewhere` only, and the `pairteardown` tests are handed the verdict ready-made.
   - The commit message lists "ended rows removed" with no covering test, and `summary.md` does not mention the loss.
   - Fix: add two rows to the `TestRemover` table, a reconciled `EntryEnded` and a gone worktree with `localReading{done: true}`. Each wants the local request with `Verdict: EntryEnded`.

2. **MEDIUM, `design`**, `internal/fabriccli/hibernatedaemon_test.go:14`
   - Summary: nothing kept shows that the anchor verb recognises a real pending hibernate request.
   - Evidence: `anchordeps.go:59-80` is a hand-written decoder with its own file name and JSON keys. `anchor_test.go:140` replaces it with a boolean, so the kept refusal row passes whatever the decoder does. `summary.md` says "nothing covers the reading of the request file".
   - Break: a renamed key or path makes the read answer false, and a prime move then ends the dobby that carries the hibernate. D5 lists the test under Goes, but Changes to D2 wins over that fate.
   - Fix: add an assertion to an existing flow, such as a prime step of `TestCommand_Anchor`. With a pending request naming a live carrier, `anchor --set` is refused and the marker is unchanged.

3. **LOW, `scope`**, `_lym/landing/summary.md`, row `TestCommand_RefusesBeforeAnyHubWork`
   - Summary: item 2 asks that a deleted refusal name the kept test driving the same refusal through the same verb, and this row names none.
   - Evidence: the deleted rows drove `subcommand requires a worktree context` (`weft_verbs.go:89`), clone's usage, `--single-repo` and `--discard-work` refusals, and `merge --continue extra`. The role-guard test named instead drives a different refusal, from `sandboxedRoleRefusal` at `weft_verbs.go:67`. The clone rules are held only as pure rules in `fabriccore/cloneflow_test.go:121` and `:125`.
   - None of these guards a listed risk, so no test is needed.
   - Fix: say in that row that no kept test drives these refusals through their verbs, and that the loss is accepted because each only stops a malformed call.

Outside this lens: `docs/research/no-fake-other-modules/fabric-batten.md:31` and `:33` still describe `removefields_test.go` and the marshalled request file in `hibernatedaemon_test.go`.

**Tool calls**
- One search over tests for clone calls with `DiscardWork` or `SingleRepo`, for other tests of `fabric remove` and the request file, and for `Verdict` uses in `pairteardown`. My context lacked other packages' coverage of these paths.

No throwaway repository was created.
