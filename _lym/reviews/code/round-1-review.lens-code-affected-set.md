```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change in the diff, I traced everything that calls, reads or asserts it and checked whether the diff leaves any of it wrong. I found no defects.

**Per-change affected set**

1. **`hubregistry.SharedShortnameRefusal` / `SharedShortnameWayForward` (new), and the text of `Records.Lookup`'s shared-shortname refusal**
   - Callers: `Records.Lookup` (`hubregistry.go:153`), `peercli.hubToLink` (`link.go:180`) and `creelfake.Hubs.Lookup` (`hubs.go:147`). All three use the shared text. Covered.
   - Tests that read the text:
     - The `TestLookup` shared row now checks the whole text against a literal. Covered.
     - `repository_test.go:111` checks only `ErrUnresolved`. Unaffected.
     - `creelengine/verbs_test.go:325` and `crosshub_test.go:759` look for `distinct shortnames` and the two paths. The new text still holds both. Covered.
   - Readers of the error further on: `machinecli.lookupHub` and `creelcli.hubDirectory.Lookup` pass the text through, so the new wording reaches them. `sandboxhub.recordedHub` adds a `find the hub %s:` prefix and then hands the error to the judge branches in change 3. Covered.
   - Docs, stencils and specs: no copy of the old wording ("remove the extra clone", "shortname never changes") remains in `docs/` (outside `docs/research`), `contracts/`, `plugins/`, `cmd/`, `PATTERN.md` or `pattern/`. Covered.
   - Doc comments: `creelfake.Hubs.Lookup` and `creelcli.hubDirectory.Lookup` still describe the behaviour correctly. The `hubregistry.go` file header (line 1–2) lists only Record, Lookup, Live and Find, and does not name the shared refusal text the file now holds. This is not a defect: the header still lets a reader find the right file.

2. **`sandboxhub.RunMayWrite`'s refusal text**
   - Callers: `driftcli/amend.go:120`, `boardcli/runsettings.go:276` and `tendercli/cli.go:178` all pass the error through. Covered.
   - Test: the `TestRunMayWrite` rows now assert each way forward. Covered.
   - The `RunMayWrite` doc comment (`sandboxhub.go:37-43`) still holds. Covered.

3. **`sandboxhub.Judge` and `judgeCaller` now pass `ErrUnresolved` errors through without adding a way forward**
   - Producers that can reach the new branches: `recordedHub`, through `ReadFacts` for `HubPathErr` and through `recordedSandboxes` for `SandboxesErr`. Both wrap `Records.Lookup`, whose refusals in both cases (no hub, several hubs) carry their own way forward.
   - `ReadFacts`' own Bolt-mismatch `HubPathErr` (`judge.go:307`) does not match `ErrUnresolved`, so it still gets the old way forward. Covered.
   - Tests: the `judge_test.go:58` and `:145` rows use a plain `errors.New` `HubPathErr`, so they reach only the old branch. No row reaches either pass-through branch. Under the test-economy rule a missing test for one refusal is not a finding, since nothing critical depends on it.
   - The `Judge` doc comment ("refuses it naming the way forward") still holds. Covered.

4. **`peercli.hubToLink`'s shared-name refusal: new text, and hub paths in place of prime worktree paths**
   - Caller: the link verb (`link.go:148`) shows it through `outputErr`. Covered.
   - Tests: `cli_test.go` has no shared-name row (the row at :442 is the no-hub case). Nothing asserts the old text, so no test is left stale.
   - Docs: no doc describes this refusal. Covered.

5. **The hub view's "Two hubs of one shortname" page (`pages.go:181`)**
   - Tests: no hubview test asserts the old text.
   - Docs: `docs/hub-view.md:92-94` states only the 409 status, which is unchanged. Covered.

6. **The Slack keeper's hub-held refusal (`keeper.go:217`)**
   - Test: the `keeper_test.go:373` row was updated. Covered.
   - The keeper's `join` refusal (`keeper.go:319-322`) is a different case, a channel also held elsewhere; its "rename that channel" step is unchanged and still correct.

7. **`creelfake` now imports `hubregistry`**
   - `PATTERN-test-isolation` and `PATTERN-test-stand-ins`: the fake stays a stand-in at the creel `HubDirectory` boundary and now reuses the production text instead of copying it. This breaks no rule.
   - Import cycle: `hubregistry`'s dependencies do not include `creelfake` or `creelengine`. None.

**Repository rules and commit messages**
- `PATTERN-refusal-way-forward` binds only the webster, shed and loom packages. None of the changed packages is bound, and no changed text offers a denied step. Covered.
- Neither commit in the range carries a `Pattern-Departure:` or `Loosened-Check:` trailer, and none is needed.
  - The `TestRunMayWrite` change tightens its check.
  - The keeper row swaps the substring it looks for, at the same strength.
  - The `TestLookup` row tightens its check.
- Declared PATTERN changes: none declared, and the diff edits neither `PATTERN.md` nor `pattern/`. Nothing to raise.
- Stencil wording: the diff changes no stencil. Not applicable.

**Findings**

None.

**Tool calls**
1. A grep of `contracts/`, `plugins/`, `docs/`, `PATTERN.md`, `pattern/` and `cmd/` for the old wording, of the tests for the judge's old way-forward texts, and of the docs for the peer-link refusal. The manifest's earlier doc grep did not cover `contracts/`, `plugins/` or `cmd/`, and the judge tests had not been searched for those texts.

I created no throwaway repositories.
