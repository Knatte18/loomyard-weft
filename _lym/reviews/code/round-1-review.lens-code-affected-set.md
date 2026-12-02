```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change in the diff, I traced what it forces outside the touched lines: callers, tests, docs and rule documents.

**Per change, the set I found:**
- `fabriccore.JudgeWarpLeftover` signature: its one production caller is `internal/fabricengine/remoteleftover.go:234`, and its test is `remoteleftover_test.go`. Both are updated. Covered.
- `AddOptions.OriginBranch`, `AddRefusalOriginBranchMissing` and `ErrOriginBranchMissing`:
  - `fabricengine/add.go` `verdictError`, the `TestAddFlow` row and the broadflows subtest are covered.
  - The package doc `internal/fabricengine/doc.go:251-257` is left stale (F3).
- `battencli.DobbyOrphans` now treats a review pair whose pull request is open as no orphan:
  - Its own doc comment is updated. Covered.
  - Its caller `beamcli/dobbydeps.go:627` needs no change. Covered.
  - Two documents still state the old orphan definition: `pattern/PATTERN-pair-remote.md:78` (F2) and `internal/dobbyengine/doc.go:176` (F4).
- New `lym pr` module:
  - `cmd/lym/main.go` registration, the `sandbox_coverage_test.go` exclusion, `docs/overview.md` and the `PATTERN-cli-cobra.md` deviation line are covered.
  - `PATTERN-github-auth` holds: `prreview` only reads, through `githubclient.New`, and imports no `internal/pullrequest`. Covered.
- `lymdirs.ReviewPairDirName`: the record path goes through `fabriclayout.HubScratchDir` plus `lymdirs`, which fits `PATTERN-lym-files`. Its lock sits beside a never-tracked file, as dobbyengine's orphan record already does. Covered.
- `prreview` tests against `PATTERN-test-stand-ins`: not covered (F1).
- "Records stay local" claim: contradicted by the existing Remove behavior that teardown reaches (F5).
- `prreview/agent.go` child spawn against `PATTERN-child-processes`: it logs the spawn but not the wait it ends (F6).
- Commit messages: no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers are needed. The a7e1989 / 5d88838 add-and-revert pair nets to no change. Covered, apart from F5's claim in f4a595c.
- Declared PATTERN changes: the directive declares none. Nothing to check.

**Findings:**

**F1 — BLOCKING, class design.** Location: `internal/prreview/head_test.go:234-329` and `internal/prreview/review_test.go:594-624`.
- The tests hand-write GitHub's answers, which `PATTERN-test-stand-ins` forbids.
  - `fakeHeads`, `scriptedHeads` and the `github.PullRequest` literals in `TestHeadOf` are written by hand.
  - They sit at prreview's own `HeadReader` seam, above `githubHeads`, the code that reaches GitHub.
  - The rule wants the stand-in below that code, answering only recordings that name their source, shared through a testkit kit such as `internal/testkit/ghrec`. It also wants a contract test.
- The "function seam the module fills itself" exception covers a function seam, not an interface standing in for an outside thing. The outside-thing rules govern GitHub.
- Evidence: `pattern/PATTERN-test-stand-ins.md:47-60` ("What it answers is recorded from the real thing, never written by hand"; "below the one module that reaches it"); `internal/testkit/ghrec/ghrec.go:1-15`.

**F2 — MEDIUM, class consistency.** Location: `pattern/PATTERN-pair-remote.md:78`.
- The rule document still defines an orphan as "one no board entry or batten record names".
- The diff adds a third keep (a review pair whose pull request is open) and a second teardown trigger (its pull request closing or merging). The rule text does not mention either.
- Evidence: `pattern/PATTERN-pair-remote.md:78`; `internal/battencli/leftoverpairs.go` lines added at 73-74 and 82-88.

**F3 — LOW, class consistency.** Location: `internal/fabricengine/doc.go:251-257`.
- The package doc says "`AddOptions` carries `Parent`, `AdoptLocal`, `AdoptOnly` and `Beam`". It omits `OriginBranch`.
- It says only a live pair's origin branch is adopted, never forked. It does not cover the named-origin-branch adoption or the new `ErrOriginBranchMissing` refusal.
- Evidence: `internal/fabricengine/doc.go:251` and `:257`.

**F4 — LOW, class consistency.** Location: `internal/dobbyengine/doc.go:176`.
- It states "An orphan pair is one that neither a board entry nor a batten record names". The review-pair keep is missing.
- Evidence: `internal/dobbyengine/doc.go:176`.

**F5 — MEDIUM, class design.** Location: `internal/prcli/cli.go`, `review` Long ("the pair's records stay local"); `internal/prreview/doc.go:68` ("the pair's records branch stays local"); commit f4a595c.
- These claims hold only while the pair stands.
  - Removal goes through `Topology.Remove`, both by the `lym fabric remove pr-<n>` the verb names and by the dobby's `pairteardown.RemoveOrphanPair` → `td.Run`.
  - Remove's detached child "pushes the weft tip and the archive tag to origin" whatever `--remote` says.
  - So the review pair's `<head-branch>-weft` records branch lands on origin, named after the author's branch.
- The diff leaves this existing behavior in place, so the new docs and the Wish's "records local" bullet are both wrong.
- Evidence: `internal/fabricengine/remove.go:3` and `:70`; `internal/pairteardown/leftover.go:64-72`; `internal/fabriclayout/branchname.go:11-12`.

**F6 — MEDIUM, class consistency.** Location: `internal/prreview/agent.go:39-40`.
- `PATTERN-child-processes` asks each spawn path to log its teardown wherever it waits for the process.
- `OpenAgentWithShuttle` logs the spawn at Info, then waits through `cmd.Output()`. It logs neither the child's exit nor its error when `runErr` is set and the envelope parses.
- Evidence: `pattern/PATTERN-child-processes.md`, "logs its teardown wherever it waits for one"; `internal/prreview/agent.go:39-53`.

**Tool calls:**
1. Grepped the callers of `JudgeWarpLeftover` and the docs that state the orphan definition: the manifest held no search for callers or rule documents outside the diff.
2. Read `PATTERN-pair-remote.md:70-90`, the orphan lines of `dobbyengine/doc.go`, the AddOptions lines of `fabricengine/doc.go`, `overview.md` and the go-github importers: these docs were not in the manifest.
3. Read the import allowlist in `githubclient/leaf_enforcement_test.go`, `githubclient.New`, ghrec's doc and the `PATTERN-test-stand-ins` hits: needed for the GitHub-boundary rules.
4. Read `PATTERN-test-stand-ins.md:8-60`: needed for the rule text behind F1.

I created no throwaway repository.
