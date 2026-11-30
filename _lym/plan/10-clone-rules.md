# Card 10 — clone-rules

**Create:**
- `plan:internal/fabriccore#CloneArgs` -> `type CloneArgs struct`
- `plan:internal/fabriccore#CloneResetCommand` -> `func CloneResetCommand(cwd string, args CloneArgs) string`
- `plan:internal/fabriccore#HubWork` -> `type HubWork struct`
- `plan:internal/fabriccore#HubWork.All` -> `func (w HubWork) All() []string`
- `plan:internal/fabriccore#HubWorkWayForward` -> `func HubWorkWayForward(cwd, hubPath, moveAside string, args CloneArgs, work HubWork) string`
- `plan:internal/fabriccore#ExistingHubRefusal` -> `func ExistingHubRefusal(cwd, hubPath, moveAside string, args CloneArgs, completed bool, work HubWork) *Refusal`
- `plan:internal/fabriccore#NamedIgnoredWork` -> `func NamedIgnoredWork(dir string, ignored []string) string`
- `plan:internal/fabriccore#IgnoredPathIsWork` -> `func IgnoredPathIsWork(entry string, written []string, mayHoldEarlierLocks bool) bool`
- `plan:internal/fabriccore#ResolveShortname` -> `func ResolveShortname(recorded string, found bool, supplied string, freshBind bool) (effective string, writeRecord bool, warning string, refusal *Refusal)`
- `plan:internal/fabriccore#AdoptRecordedAnchor` -> `func AdoptRecordedAnchor(recorded, source, requested string, requestedExplicitly bool) *Refusal`
- `plan:internal/fabriccore#SubpathBeforeReset` -> `func SubpathBeforeReset(markerFound bool, recorded, source, requested string, warpHasDir bool) *Refusal`
- `plan:internal/fabriccore_test#TestCloneRules` -> `func TestCloneRules(t *testing.T)`

**Extends:**
- `internal/fabriccore/doc.go`

**Edit:**
- `internal/fabricengine#cloneResetCommand`
- `internal/fabricengine#hubWorkWayForward`
- `internal/fabricengine#existingHubError`
- `internal/fabricengine#hubWorkOriginLacks` -> `func hubWorkOriginLacks(hubPath string) (fabriccore.HubWork, error)`
- `internal/fabricengine#RefuseHubWithoutBolt`
- `internal/fabricengine#checkResetTarget`
- `internal/fabricengine#storeWorkOriginLacks`
- `internal/fabricengine#ignoredWork`
- `internal/fabricengine#mayHoldWork`
- `internal/fabricengine#isEarlierLayoutLockFile`
- `internal/fabricengine#resolveEffectiveShortname`
- `internal/fabricengine#adoptRecordedAnchor`
- `internal/fabricengine#checkSubpathBeforeReset`
- `internal/fabricengine#TestResolveEffectiveShortname`

**Delete:**
- `internal/fabricengine#hubWork`
- `internal/fabricengine#hubWork.all`

**Uses:**
- `internal/fabriccore_test#checkVerdicts`
- `internal/fabricengine#moveAsideWayForward`
- `internal/fabricengine#usableShortname`

**Intent:** Move the clone's rules that today sit in `clone.go`, `shortnamebinding.go` and `resetsubpathcheck.go` beside its reads into `internal/fabriccore` as pure rules, which card 11's clone flow and `RefuseHubWithoutBolt` call (D2, D6).
Every message stays as today (D5).

`CloneArgs` is the part of `fabriclayout.CloneOptions` a way forward spells: single-repo, shortname, subpath, force-bootstrap, the two URLs and discard-work.
`CloneResetCommand` is `cloneResetCommand`, and `HubWorkWayForward` is `hubWorkWayForward`, handed the move-aside text `moveAsideWayForward` builds from its disk listing, which stays the engine's.
`HubWork` is `hubWork`'s two lists, in-use first, and `HubWork.All` its `all`: the engine's `hubWork` goes, and `hubWorkOriginLacks` returns a `fabriccore.HubWork` to its callers `existingHubError`, `RefuseHubWithoutBolt` and `checkResetTarget` (`grep -n 'hubWork\b\|\.all()' internal/fabricengine/clone.go`).
`ExistingHubRefusal` is `existingHubError`'s choice once the hub's work was read: a completed hub's "is whole" refusal; one holding work, naming it and `HubWorkWayForward`; otherwise the `--reset` clone. Each `Reason` is today's text up to the "; " before "way forward:", and `WayForward` the rest, starting with the words `way forward: `, as the core's existing refusals spell it (`internal/fabriccore/pushside.go`), so `Refusal.Error`, which joins the two with "; ", prints today's message.
A hub whose work cannot be read stays `existingHubError`'s own branch, wrapping the read error with `%w` as today, so `errors.Is` still sees it.
`NamedIgnoredWork` is `storeWorkOriginLacks`' naming of at most `ignoredPathsNamed` ignored paths with "and %d more".
`IgnoredPathIsWork` is `mayHoldWork` without its link read: the lock files an earlier layout left, a `.lym` or records lock segment and a written path are none of the work; `mayHoldWork` keeps the `fslink.IsLink` read after it, and `isEarlierLayoutLockFile` moves into the rule.
`ResolveShortname` is `resolveEffectiveShortname` after the supplied value's validation, which stays in the engine since `agentname.ValidateShortname` sits outside the core's import set; its refusals keep today's texts.
`AdoptRecordedAnchor` and `SubpathBeforeReset` are the comparisons `adoptRecordedAnchor` and `checkSubpathBeforeReset` make once the engine has validated the recorded anchor with `lymcwd.ValidateAnchorRel` and staged the clones.

**Tests.**
`TestCloneRules` (tier0, parallel) has rows for the reset command with each flag, the way forward of a hub in use and one with store work, each of `ExistingHubRefusal`'s three refusals, the named-paths cap, each ignored-path case, each shortname resolution and refusal, the recorded anchor matched, mismatched and unrequested, and the subpath check's adopt and create refusals.
It adds about 0.05 seconds to a tier0 run.
`TestResolveEffectiveShortname`, the engine's tier0 table, keeps only its invalid supplied-value row, since the validation stays the engine's; its other rows are the shortname rows.

`internal/fabriccore/doc.go` gains: the rules of a clone's refusals and ways forward, what in a hub counts as work origin lacks, and the shortname and anchor a clone takes.

**ImpactSummary:** the clone's pure decisions move to the core behind the same engine helpers; `CloneHub`, `RefuseHubWithoutBolt` and the reset check print the same messages, and one tier0 table moves.

**Commit:** 10: fabric: move the clone's refusals and ways forward into fabriccore
