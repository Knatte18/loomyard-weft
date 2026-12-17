```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change the diff makes, I checked everything that calls, reads or asserts it.

**Affected set per change:**

1. **Step 5 now matches only by script name, no longer by the `lymfarm SSH` title.** Set: `TestRenderFarmSetupScript` assertions (`farm_test.go:795-797`), `docs/gate-farm.md:74`, `farmdoc.go:65`, the `farmSetupScript` doc comment (`farmssh.go`). Covered.
2. **Step 7 boot task replaces the keeper window.** Set:
   - `farmSetupTitle` doc comment.
   - `farmdoc.go:56-66`, the `docs/gate-farm.md` steps list and the paragraph at line 90.
   - The `farmSetupScript` header comment and its `rem` lines.
   - The Ready line.
   - Test assertions.
   - `pattern/PATTERN-gate-farm.md` "Root steps lie in two scripts" (still true).
   - `docs/overview.md:1352-1353`, which says "the operator runs it there once, and again only when pair, asking over SSH, finds a package a hub needs lacking". That is consistent with the new behaviour.

   Covered, with one exception: the stop filter duplicates the keeper's command literal (finding 2).
3. **`runFarmPair` setup-line wording.** Set: `pair_integration_linux_test.go:297` asserts "holds this hub's packages, so this hub needs no setup step there", which still holds. `internal/gatecli/doc.go:437` is consistent. Not covered: machines set up by the earlier script (finding 1).
4. **The `lymdirs.FarmSetupScriptName` comment.** It is consistent with `docs/overview.md:1353`. Covered.
5. **`docs/gate-farm.md` watch-window line 219, which drops "beside `lymfarm SSH`".** Lines 222-223 still read correctly. Covered.
6. **Commit message.** It matches the diff and carries no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer. The removed no-task assertion is a reversed requirement the record asks for. No declared PATTERN changes. Covered.
7. **Stencils, fixtures and contracts.** None name the keeper window, the reboot rerun or the task. Covered.

**Findings:**

1. **MEDIUM, design** — `internal/gatecli/pair.go:307-308`.
   - Summary: for a farm machine last set up by the earlier script (keeper window, no task) that already trusts the key and holds the packages, the default branch prints "its task lymfarm SSH keeps the farm reachable from every boot". That is false, because no such task exists until the new script runs once more. No path in `runFarmPair` or the docs tells the operator to run it again: `docs/overview.md:1353` says to rerun only when a package is lacking. A machine set up before this change therefore stays down after a reboot, and lym says it won't.
   - Evidence: `pair.go:295-308`, `docs/overview.md:1353`, and the old step 5 removed in `002-internal-gatecli.diff:206-208`.
2. **BLOCKING, consistency** — `internal/gatecli/farmssh.go`, `farmKeeperCommand` and step 7 of `farmSetupScript`.
   - Summary: the keeper's WSL hold, `wsl.exe -u root -e sleep infinity`, is written as one literal in `farmKeeperCommand`. Step 7's stop filter matches it through a second literal, `'-u root -e sleep infinity'`. This is a repeated literal that can go stale, which `PATTERN-code-conventions` "Named constants" forbids. If the keeper's command changes without the filter, a rerun leaves the old `wsl.exe` keeper running next to the new one, against the record's "so one keeper runs".
   - Evidence: `002-internal-gatecli.diff:154` and `:225`; `pattern/PATTERN-code-conventions.md` "Named constants".

**Tool calls:**
1. Grep of the repo for keeper, reboot and window wording: to find docs, stencils and code outside the diff that still assume a keeper window. My context held only the diff's files.
2. Narrowed grep for farm-specific references and for files using `farmSetupTitle`, `renderFarmSetupScript` and `runFarmPair`: the first grep was too noisy.
3. Read of `farmmachine.go` references, pair tests asserting the changed messages, and the farm wording in the overview and README: to find tests and docs that read the changed setup-line text.
4. Read of `docs/overview.md:1345-1385` and the setup-script rerun wording in `gatecli`: to check what the overview tells the operator about rerunning the script.

I created no throwaway repositories.
