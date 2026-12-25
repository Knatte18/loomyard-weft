```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced each change in the diff to a goal point of the decision record, and each goal point to the changes that build it.

The record has only its `## Goal`, with no `Added after Discussion` entries. No commit carries a `Pattern-Departure:` trailer.

**Changes, and the goal point each traces to**

| Change | Traces to |
|---|---|
| `actioncli/cli.go`: runner keeps its record | place child-processes |
| `PATTERN-config-layers`: `StackLayers` callers (`modelspec`, three layer readers) | place config-layers 1 |
| `PATTERN-config-layers` and the `loomengine/config.go` comment: assist fan keys | place config-layers 2; the comment is a restatement |
| `PATTERN-cwd-resolution` and its `PATTERN.md` line: three engines | place cwd-resolution 1; the index line is a restatement |
| `PATTERN-cwd-resolution` constructors, `burlerengine/doc.go` | place cwd-resolution 2; `doc.go` is a restatement |
| `PATTERN-dobby-runs` | place dobby-runs |
| `PATTERN-fabric-boundary`, header of `destructiveguard_test.go` | place fabric-boundary; the header keeps the guard in step |
| `PATTERN-fabric-core` | place fabric-core |
| `PATTERN-gate-farm` | place gate-farm |
| `PATTERN-language-table` | place language-table (the guard already lists the file) |
| `PATTERN-reed-panes` | place reed-panes |
| `PATTERN-single-repo-hub`: help text | place single-repo-hub 1 |
| `PATTERN-single-repo-hub`: `PrimaryWeftBranch` | place single-repo-hub 2 |
| `burlerengine` `parseReviewHeader`, `CheckReviewRound` | place sole-parsers |
| `PATTERN-test-isolation`: `farmstart` | place test-isolation 1 |
| `PATTERN-test-isolation`: kit assertions | place test-isolation 2 |
| Markers on the farm-route and network-module guards | place test-speed |
| `PATTERN-tolerant-records` | place tolerant-records |
| Two comments in `configstrictness_test.go` | stale comment 1 |
| `tapestry-rows-before-motif.yaml` comment | stale comment 2 |
| PR-Review comment in the arras, darn, hardener and sampler recipes | **none** (finding 3) |

**Goal points, and what builds them**

- **All 18 places:** each has a change. cwd-resolution 2 and test-isolation 2 are incomplete (findings 1, 2 and 4).
- **Both stale comments:** built.
- **Hand check of `docs/overview.md`:** no diff. `_lym/landing/summary.md` reports the section agrees and is unchanged. The section and `lymcwd.md` as I read them bear that out.
- **"Where a rule's text is restated … correct that too":** built, except `internal/cliwire/doc.go` (finding 1).
- **"Keep the rule's guard test in step":** built.
- **"When it is large, leave both and name it":** no such case arose.

**Findings**

1. **LOW, scope. `internal/cliwire/doc.go:25`**
   - Summary: the package doc still states the old rule, that `hubgeom` and `standalonegeom` "remain the only Geometry-struct constructors". The diff corrected the same restatement in `burlerengine/doc.go` but missed this one.
   - Evidence: `internal/cliwire/doc.go:23-25`; the exceptions now listed in `pattern/PATTERN-cwd-resolution.md`, section Constructors.
   - Fix: limit the sentence to what holds for `cliwire`, for example that the two packages build the geometry of a standalone-capable CLI's run. Or drop the "only" claim.

2. **LOW, scope. `pattern/PATTERN-cwd-resolution.md`, section Constructors**
   - Summary: the closed list of production exceptions leaves out `reedengine`. Its `EndSessionByName` builds a `reedengine.Geometry` holding only `SocketKey`.
   - Evidence: `internal/reedengine/overlay.go:299`.
   - Fix: add a bullet saying `reedengine`'s `EndSessionByName` builds one that carries only the socket key its scan reads.

3. **NIT, scope. `contracts/recipes/arras-recipe.yaml:38`** (also the PR-Review comment in `darn-recipe.yaml`, `hardener-recipe.yaml` and `sampler-recipe.yaml`)
   - Summary: four shipped recipe files change, though the entry names only the testdata comment. The sentence restates no pattern rule, and no traced change makes it stale.
   - Evidence: the goal's "Stale comments not changed" names only `tapestry-rows-before-motif.yaml`; the four hunks are in `003-contracts-recipes.diff`.
   - For the handler: the edits touch comments only and remove the same stale sentence, and `summary.md` declares them. Leaving them in place is defensible.

4. **LOW, scope. `pattern/PATTERN-test-isolation.md`, section Enforcement**
   - Summary: "with these exceptions" reads as a complete list, but other kit assertions go beyond the kit's own setup.
   - Evidence:
     - `formkit.Find` fails when the page under test holds no matching form (`internal/testkit/formkit/formkit.go:82`, called from `internal/hubview/boardwrite_test.go:122`).
     - `testmain.KillPushersOnCleanup` fails on a pusher that outlives its kill (`internal/testkit/testmain/pushers.go:44`).
     - `farmkit` fails on the listener's run error (`lymnet/testkit/farmkit/farmkit.go:101`).
     - `tmuxrec` also fails when no call reached the replay (`internal/testkit/tmuxrec/session.go:237`), which the stand-in bullet does not cover.
   - Fix: add these to the list.

**Tool calls (2)**

1. The `cliwire` doc, the `RefNamespace{}` comparisons, `expireRealignedReflogs`, the `reedengine/overlay.go` body, two `docs/overview.md` spans and the `formkit.Find` callers. My context held only single grep lines of these.
2. `cleanupremotewarp.go`, `archiveTagNamespaceAt` and its callers, to test the "one lifecycle branch" claim. My context held only the comparison line. The branch there only lists stray tags, so I raise no finding.

I created no throwaway repositories.
