```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens, covering what the diff forces outside the lines it touches.

**List: per change, the set found and whether it is covered**

| Change | Affected set | Covered? |
|---|---|---|
| `argsarity_test.go`, `cli_refusals_test.go`, `envelope_test.go`, `help_test.go`, `removefields_test.go`, `verbdecisions_test.go` deleted | No reference in code, `cmd/lym` guard lists or `pattern/`. `cmd/lym`'s entries for this package name `anchor.go`, `cli_test.go` and the package itself. | Covered |
| Same deletions, docs | `docs/benchmarks/test-redundancy.md:548-551` names four deleted tests. It is generated measurement output and `summary.md` says it is left alone. | Covered |
| Same deletions, research inventory | `docs/research/no-fake-other-modules/fabric-batten.md:31` lists the stand-in in `removefields_test.go`. | **Not covered, finding 1** |
| `TestHibernateDaemonLive` and `HibernateDaemonLiveForTest` deleted | No caller of the test export is left. `hibernatecli.RequestPath` still has production callers (`beamcli/dobbydeps.go:421`, `hibernatecli/deps.go:102`). The `TerminalPhases` entry in `cmd/lym/testonlycode_linux_test.go:74` still holds, since the kept test reads it. The comment on `hibernateEndedPhases` in `anchordeps.go` still holds. | Covered |
| Same deletion, research inventory | `fabric-batten.md:33` lists the marshalled `hibernateengine.Request` file in `hibernatedaemon_test.go`. The diff removes it. | **Not covered, finding 1** |
| `anchorFake` and `fakeChange` trimmed | `fabric-batten.md:29-30` still describes both. Every remaining field is read by a kept test. | Covered |
| `TestRemoveVerdict` deleted, `TestRemover` trimmed | No doc or guard names either. Production `settle` and `settleGonePair` are still driven by `TestCommand_RemoveScenario`. | Covered, but see finding 4 |
| `TestSandboxedRoleGuard` trimmed | The file header still matches the subtests, and imports and helpers are still used. | Covered |
| Clone and merge usage refusals deleted | `fabriccore/cloneflow_test.go:121,125` holds the `--discard-work` and `--single-repo` rules. | Covered |
| Path-flag refusal of a verb other than push (`weft_verbs.go:89`) loses its test | No kept test reaches it. | **Not covered, finding 3** |
| The study's two additions to the keep rule are applied | `docs/research/test-cut-fault-study.md` and its index entry | **Not covered, finding 2** |
| Production functions behind deleted tests | `cloneDestination`, `startDobbiesThroughBeamStart`, `reconcileReport`, `writeMergeEnvelope`, `mergeInChecksInFlight`, `websterInFlightWarnings`, `removeFields` and the envelope helpers. No production code changed. The production callers I read are intact; I did not search for a caller of `removeFields`. | Covered |
| `filelength_test.go` ratchet | It lists production files only, none in `fabriccli`. | Covered |
| Stencils, declared PATTERN changes, `Pattern-Departure:` trailers | None in the diff, none declared. | Nothing to check |

**Findings**

1. **BLOCKING, class `consistency`**, `docs/research/no-fake-other-modules.md:8` (the `outcome` field) and `docs/research/README.md:628`
   - **Summary:** The diff removes two stand-ins this study lists with verdict `real`, but updates neither the study's outcome nor its index entry.
   - **Stand-ins:** the `RemoveResult` and `SessionResult` literals of `removefields_test.go`, and the marshalled `hibernateengine.Request` file of `hibernatedaemon_test.go`.
   - **Rule:** `PATTERN-research-preamble` says a change that acts on a study updates its preamble and index entry in the same change. The decision record's `## Constraints` asks for the same two edits when a part removes a standing fake. The outcome already carries such a sentence for the `dobbyengine`, `battencli` and `battenshed` cut.
   - **Fix:** add one clause for `internal/fabriccli` to both places. Leave the inventory rows, since the pattern keeps the rest of the report as it was.
   - **Severity:** BLOCKING because the instructions make any violation of a listed constraint BLOCKING.
   - **Evidence:** `docs/research/no-fake-other-modules/fabric-batten.md:31,33`; `pattern/PATTERN-research-preamble.md`, `## Rule`.

2. **BLOCKING, class `consistency`**, `docs/research/test-cut-fault-study.md:7-9` and `docs/research/README.md:633`
   - **Summary:** Both places say "open; nothing has yet acted on the study", which this change makes false.
   - **Why:** the board entry's "Changes to D2" takes the study's two additions to the keep rule, and this diff is cut by them. The commit message and `summary.md` both use the fifth risk, a wrong record or run state.
   - **Fix:** state in both places that the `fabriccli` tier0 cut applied the two additions and that the W10 rows are still to be added. If the status becomes `acted-on`, the index outcome must not open with "open".
   - **Severity:** same ground as finding 1. It is weaker if the handler reads "acts on" as closing the study's own gaps.
   - **Evidence:** `docs/research/test-cut-fault-study.md`, `## Verdict on the standard for the next cut`; `git log` shows no later commit on the study's file.

3. **LOW, class `consistency`**, the commit message's `Loosened-Check: TestCommand_RefusesBeforeAnyHubWork` line and the matching row in `_lym/landing/summary.md`
   - **Summary:** The line offers `TestSandboxedRoleGuard` as still driving "the path-flag refusal", but that is a different refusal.
   - **Why:** the deleted rows checked "subcommand requires a worktree context", which any caller gets at `weft_verbs.go:89`. The role-guard cases (`roleguard_test.go:303,425`) stop earlier, at the sandboxed-role guard, and never reach that line. So no kept test drives it for `status` or any other verb.
   - **Fix:** the summary should say that the bypass refusal of verbs other than push is now untested, or a kept test should drive it without a task strand name.
   - **Evidence:** `internal/fabriccli/weft_verbs.go:89`; the deleted `cli_refusals_test.go` rows `WeftPathWithNonPushVerb` and `WarpPathWithNonPushVerb`.

4. **NIT, class `consistency`**, the commit message's `Loosened-Check: TestRemoveVerdict` line
   - **Summary:** It says "of 15 rows", but the deleted table holds 14.
   - **Note:** the other row counts in the trailers match the diff. A pushed commit cannot be amended here, so this may be left.
   - **Evidence:** `diff/002-internal-fabriccli-part2.diff`, the `TestRemoveVerdict` table.

**Tool calls (2)**

- A search for the deleted file and test names, the head of `test-redundancy.md`, `filelength_test.go` and `cmd/lym`'s `fabriccli` entries. The parent's search hit was truncated and did not cover the guard lists.
- `git log` on the research files, the production callers of `RequestPath`, and mentions of the fault study. I needed these to tell whether an earlier commit had acted on the study and whether a deleted test was a production function's last caller.

No throwaway repository was created.
