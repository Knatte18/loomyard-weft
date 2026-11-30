```yaml
lens: fix-affected-set
outcome: reported
```

Task: re-ran the set-premised findings' searches to check the fix covers every member.

**Findings left unchecked:** none. F6, F7 and F11 have no set premise, and F1's single stand-in site was already settled by the parent's `treePasses` grep.

**Findings**

1. **LOW.** F8 sibling, `internal/loomcli/arm.go:389-390`. The `verifySource` doc still says a pawl run's "Finalize runs the `finalize` gate key over the whole merged tree." A Finalize that narrows runs it with `--diff`, and nothing in `gateAndFix` excludes a pawl run. The fix qualified `cli.go` and `gatecli/doc.go` but not this site.

2. **LOW.** F8 sibling, `internal/gateslot/template.yaml:18`. The `# The keys lym reads:` comment describes `webster, parent-align, finalize and adopt` as "scope all, the whole tree, or no tier once gate…", with no `--diff` qualifier for the narrowed landing. This is the hub-facing description of the `finalize` key.

3. **LOW.** F10 set, `internal/landingshed/verifygate.go`, the `passedByAnotherCall` filter. The review's fix aimed at "only a gate key's whole or tree-scoped call counts", but the filter excludes only ` -- ` and red-first commands. A card-scoped call still counts: `weaverengine/strand.go:134-137` records the batch gate call, which runs over named cards, through `verifytree.Verify`. A `--gate batch --card …` pass on the merged tree is therefore enough to narrow. The new doc comment and the summary's list of passes that don't count both omit it. The `--diff` run computes its own impact set, so the documented bound still holds; only the predicate claims more than it checks, which was F10's premise.

**Covered**
- **F2:** the only `verifySource` constructions are `planVerifySource` and `darnVerifySource`, and both fill `gateRunsWhole`. `envkit` and both seam lists have it too.
- **F4:** the search found no remaining "the parent's tip passed" claim.
- **F5:** the `docs/research/README.md` index line doesn't repeat the waiting claim.
- **F9:** the other whole-tree-at-landing statements I saw still hold.
- **F3:** `--diff` is now emitted.

**Outside scope:** `testRequest.words()` also never emits `--stop-on-fail`, although `testRequest.stopOnFail` and the flag exist (`cli.go:141`). A capped agent call would drop it the same way it dropped `--diff`. The review didn't ask about it and the fix didn't make it worse, so it isn't a finding; I didn't check whether the runner receives it some other way.

**Tool calls (6 of 6)**
- `grep type testRequest` in `run.go`: looking for the field list to compare against `words()`; it returned nothing because the type is in `cli.go`.
- Repo-wide grep for "tip passed", "whole tree at landing" and "scope all" phrasings (F4, F5, F8, F9): context held only the named sites.
- Grep for `verifytree.Verify` callers and call renderers (F10): context didn't list which commands get recorded.
- Grep for `verifySource{`, `GateTiers` and `Deps` constructions, plus the research README (F2, F5): checked after the edits.
- `arm.go`, `weaverengine/strand.go` and `template.yaml` spans: none were in context.
- `testRequest` fields and flag registrations in `cli.go`: neither was in context.
