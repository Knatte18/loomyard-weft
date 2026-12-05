---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/fabriccli/reconcile_missingbolt_integration_test.go:195
    summary: The rewritten-tag case makes origin's rewritten commits inside the records store, so the store already holds them and the FETCH_HEAD fetch in tagsOriginLacksByTree, the path the reported hub takes, never runs under any test.
    fix: "In the OldLayout row's tag block, build each rewritten commit in origin instead of in the store. Read the pushed parent with `parent := gitkit.Git(t, records, \"rev-parse\", \"HEAD\")`. Make the empty tree with `gitkit.Git(t, h.RecordsBare, \"hash-object\", \"-w\", \"-t\", \"tree\", os.DevNull)`. Run `commit-tree <originTree> -p <parent> -m ...` in h.RecordsBare, then `update-ref refs/tags/<tag> <sha>` there, in place of the commit-tree and push in the store. Keep the local tags made in the store and the `1 commit(s) of <records> that origin lacks` assertion. Also assert that `git for-each-ref refs/heads refs/remotes` in the store reads the same before and after the reset call, so a fetch that writes refs fails the row. Unverified: that the row then fails when the fetch is removed. Reasoning says it does, because CommitTree fails on the missing commit and the count reads 2, but no run confirmed it."
  - id: F2
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/runprofile/reinterpret.go#ReinterpretFlatProfiles
    summary: flatProfile calls a profile flat when any value at module depth is not a mapping, so a per-recipe profile the template names that has one null or scalar module block is replaced whole and loses its valid recipe blocks.
    fix: "In internal/runprofile/reinterpret.go, have flatProfile also report whether the profile holds any mapping at module depth, which is a recipe block of the per-recipe shape. For example, return (flat, mixed bool), where mixed means some value at module depth is a mapping and another is not. In ReinterpretFlatProfiles, give a mixed profile the same treatment as the alias branch: flag it with the editor way forward and leave it as it is, before the replacement branch. Add one row to TestReinterpretFlatProfiles for that case: `light:\\n  darn:\\n    darn: {writer: opus}\\n  loom:\\n    loom:\\n`. Expect the file back unchanged and one flagged line for profiles.light."
  - id: F3
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/fabriccli/fabric.go:665
    summary: The comment above the RefuseHubWithoutBolt call still names only a hub a killed clone left, though the refusal now also covers a hub of the old layout.
    fix: "In internal/fabriccli/fabric.go, in runReconcile, reword the two-line comment above `fabricengine.RefuseHubWithoutBolt(l)` to: `// A hub without its Bolt repository, as a killed clone or the old layout leaves it, fails the pull below with a raw git error;` followed by the existing second line."
---

### [MEDIUM] The rewritten-tag test never drives the fetch of origin's commits

**Location:** `internal/fabriccli/reconcile_missingbolt_integration_test.go:195`
**Issue:** The test makes `rewritten` with `commit-tree` in the records store and then pushes it, so `HasCommit(originCommit)` is true and `tagsOriginLacksByTree` never fetches.
In the hub the board entry reports, origin's history was rewritten elsewhere, so the store lacks origin's commits and the fetch is the only way the tree check can succeed.
A broken fetch only logs a warning and counts the tag as work, so a wrong refspec or a missing fetch would make the fix fail again with every test green.
A dropped `--refmap=` would let an unlocked fetch write remote-tracking refs, which the allowlist entry rules out, and no test would catch that either.
This behaviour broke before: it is the refusal the board entry reports.

### [LOW] A mixed-shape profile is replaced whole as if it were flat

**Location:** `internal/runprofile/reinterpret.go#ReinterpretFlatProfiles`
**Issue:** `flatProfile` returns true on the first value at module depth that is not a mapping.
A per-recipe profile with one null module block, such as `light: {darn: {darn: {writer: opus}}, loom: {loom: null}}`, is therefore replaced with the template's `light` profile, and its valid recipe blocks are dropped.
Such a file already fails `decodeProfile`, and the replacement is flagged, so the loss is reported and not silent.
The hand fix it needs touches one block, though, and the reinterpretation throws away the rest.

### [NIT] Stale comment at the reconcile refusal's call site

**Location:** `internal/fabriccli/fabric.go:665`
**Issue:** The comment says the refusal catches "A hub a killed clone left without its Bolt repository".
`RefuseHubWithoutBolt` now also refuses, and names, a hub of the old layout.

## Rejected

- The hub reconcile's profiles follow runs before `applyReinterpretations` and might fail on a flat file (affected-set, out of lens). Rejected because nothing showed it fails. On a flat block, `MoveSettings` looks for module paths one level below the flat keys, and nothing is there. `FollowTemplate` may add template keys, but the reinterpretation then replaces a template-named flat profile whole. The concern stays unproven, and no finding rests on it.
- The fetch now also runs in `RefuseHubWithoutBolt` and in a plain clone over a standing hub, not only in `--reset` (affected-set, out of lens). Rejected because every one of these paths already queried origin through `ls-remote` while reading the hub's work. The fetch writes FETCH_HEAD and objects alone, as the correctness lens confirmed in a throwaway repository. The allowlist's `--refmap=` reason matches an existing entry.
- The tag-tree rule is decided in `fabricengine`, not `fabriccore` (`PATTERN-fabric-core`). Rejected because the rule extends `countCommitsOriginLacks`, which was already the engine's read of one snapshot fact: the count of commits origin lacks, with its existing exclusions such as pull-request refs. The core's dirtiness decision still reads that count.
- The row that expects the template's `docs` profile takes its value from `ConfigTemplate()` (possible tautology). Rejected because the template is the specification the board entry names ("the template's shape"), not a formula the code under test computes.
