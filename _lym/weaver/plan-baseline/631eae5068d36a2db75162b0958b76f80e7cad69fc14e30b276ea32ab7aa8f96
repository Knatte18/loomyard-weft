# Card 5 — records-layout-rules

**Create:**
- `plan:internal/fabriccore#RecordsNamespaceOf` -> `func RecordsNamespaceOf(refspecs []string) (heads, tags string, found bool)`
- `plan:internal/fabriccore#RecordsStoreClaim` -> `func RecordsStoreClaim(listing, pushKey string) string`
- `plan:internal/fabriccore#RecordsLayoutMessage` -> `func RecordsLayoutMessage(dir, claim, remote string, originMissing bool) string`
- `plan:internal/fabriccore#OriginLayout` -> `type OriginLayout struct`
- `plan:internal/fabriccore#ParseOriginLayout` -> `func ParseOriginLayout(lsRemote, legacyRef string) OriginLayout`
- `plan:internal/fabriccore#CodeRootProbe` -> `type CodeRootProbe struct`
- `plan:internal/fabriccore#OneURLCloneRefusal` -> `func OneURLCloneRefusal(layout OriginLayout, opts fabriclayout.CloneOptions, probe *CodeRootProbe) (refusal string, needProbe bool)`
- `plan:internal/fabriccore#WeftProbeFacts` -> `type WeftProbeFacts struct`
- `plan:internal/fabriccore#WeftProbeVerdict` -> `func WeftProbeVerdict(facts WeftProbeFacts) (verdict WeftProbeFacts, next Field)`
- `plan:internal/fabriccore_test#TestRecordsLayoutRules` -> `func TestRecordsLayoutRules(t *testing.T)`

**Edit:**
- `internal/fabricengine#originNamespaceAt`
- `internal/fabricengine#recordsStoreClaim`
- `internal/fabricengine#readOriginLayout`
- `internal/fabricengine#originLayout`
- `internal/fabricengine#refuseOneURLClone`
- `internal/fabricengine#probeWeftBinding`
- `internal/fabricengine#cloneSteps.readLayout`
- `internal/fabricengine#TestOriginNamespaceAt`
- `internal/fabricengine/doc.go`
- `internal/fabriccore/doc.go`

**Delete:**
- `internal/fabricengine/recordslayout_refnames_integration_test.go`

**Uses:**
- `internal/fabriclayout#CloneOptions`
- `internal/fabriclayout#RecordsNamespaceRoot`

**Intent:**
The rules of the one-repository layout and of the pre-hub probes move into a new `internal/fabriccore/recordslayout.go`; the engine functions keep their signatures and their git reads, and each message keeps today's text byte for byte (D5).

- `RecordsNamespaceOf` answers the records namespace from a store's origin fetch refspecs: a refspec whose source, after a leading `+`, starts under the namespace's branches answers the namespace from `fabriclayout`'s `RecordsNamespace` constants, and any other set answers none.
- `RecordsStoreClaim` parses the `git config --get-regexp` listing `recordsStoreClaim` reads and names the setting that marks a records store: the prime's records branch key with a value, a push refspec into the namespace, or a branch's merge setting under it; empty when none does.
- `RecordsLayoutMessage` words the error of a records store whose layout cannot be read, for a missing namespaced fetch refspec and for a missing origin; `originNamespaceAt` wraps it in today's `sentinelError` matching `ErrRecordsLayout`, and keeps its cache, its `.git` probe and its rule that a failed read is not cached.
- `ParseOriginLayout` parses the `ls-remote --symref` output `readOriginLayout` reads into origin's default branch, the namespace's branches by local name, the board tip and whether the earlier layout's board branch stands; `originLayout` holds the core's value, so `cloneSteps.readLayout`, which reads its board tip and branches, reads them through it.
- `OneURLCloneRefusal` is `refuseOneURLClone`'s decision: the earlier layout refused with or without `SingleRepo`; without it, records and no board refused as a stopped seed; with it, a board refused, and only then the code origin's root asked for (`needProbe`) and judged (a binding refused as a records repository, records refused as the earlier layout).
  The engine runs `probeCodeOriginRoot` only when the rule asks, so no clone starts a probe it does not start today.
- `WeftProbeVerdict` is `probeWeftBinding`'s judgment as a phased rule over `WeftProbeFacts` (unborn HEAD, the shortname read, the anchor at HEAD and on the main weft branch, the binding's value, the superseded marker):
  it names the next read in today's order and stops reading once the verdict is known, so the superseded marker is read only when neither binding nor anchor holds, and the main weft branch only when HEAD lacks the anchor.
  The shortname's usability stays the engine's `usableShortname`, whose answer the facts carry.

Tests.
`TestRecordsLayoutRules` is a tier0 table in `internal/fabriccore`, adding about 0.1 seconds to one `tier0` run, with rows for:
a namespaced refspec, a `+` refspec, git's default refspecs and none;
each claim and a listing with none; both layout messages;
the `ls-remote` parse with a symref, the legacy board branch, a namespaced branch and an unmapped ref;
each one-URL refusal and the no-refusal answers, and the probe asked only with `SingleRepo` and no board;
each probe verdict (unborn, binding found, a binding whose value is blank falling through to the anchor checks, the anchor at HEAD with no main-weft read, the anchor only on the main weft branch, superseded marker, none) and the next read before each.
`TestOriginNamespaceAt` keeps its rows that need a repository: identity for a missing path, a directory without `.git` and a store without origin; the namespaced refspec read and cached; a failed read not cached.
It also keeps its `OriginRemoved` and `OnlyABranchMergeSettingLeft` rows, now asserting `errors.Is(err, ErrRecordsLayout)` on a real store while the core table holds the wording:
they alone reach `originNamespaceAt`'s `gitrepo.ErrRemoteNotConfigured` branch and the `branch.*.merge` key of the `--get-regexp` pattern `recordsStoreClaim` builds.
Its `FetchRefspecUnset` and `CodeFetchRefspec` message rows go to the core table.
`recordslayout_refnames_integration_test.go` goes with its one test, `TestOriginRefNamesAt_NamesTheRefsTheStoresOriginHolds`: its rule is the namespace read the kept rows hold and `gitrepo.RefNamespace`'s own mapping.
`TestOneRepositoryMerge_RefusesARecordsStoreThatLostItsFetchRefspecs` stays: it alone holds that `MergeIn` reaches the lost-refspec refusal before it acts.
The clone tests that reach these rules on real origins (`TestCloneHub_OneURLRefusals`, `TestCloneSingleRepo_SeedsTheNamespace`) keep passing unchanged.
`internal/fabriccore/doc.go` gains the layout rules' paragraph and `internal/fabricengine/doc.go`'s "one-repository layout" section points at them.

**ImpactSummary:** five engine functions keep their signatures and about thirty callers of `originNamespaceAt` are untouched; clone's layout read reads the core's value, and one tier1 test that held the namespace read twice goes.

**Commit:** 5: fabric: move the records store layout and probe rules into the core
