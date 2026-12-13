```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens, covering what the diff's changes force outside the lines it touches.

**Per change, the set found, covered or not:**
- **`internal/autorunfiles` (new package, `Touched`).**
  - Callers are `landingshed.AutorunFilesChanged` and `autorunStop` (covered).
  - The test is `TestTouched` (covered).
  - The package doc names it the one list (covered).
  - `docs/overview.md` names it in the Finalize paragraph (covered).
  - The landingshed import allowlist admits it, with a `Loosened-Check` trailer (covered).
- **`landingshed.AutorunApproval`, `ReadAutorunApproval`, `WriteAutorunApproval`, `AutorunFilesChanged`.**
  - Callers are `loomcli/autorunapprove.go` and `autorunStop` (covered).
  - Tests are `TestAutorunApproveVerb` and `TestFinalize_AutorunFiles` (covered).
  - `internal/state` is admitted to the allowlist with a trailer (covered).
- **`Deps.AutorunApproval` field.**
  - `landingDeps` fills it (covered).
  - The reflection walk in `TestLandingDeps_EveryFieldPopulated` covers it, since the field is not in its `unfilled` map (covered).
  - `intentionallyNil` in `wiring_seams_test.go` admits it, with a trailer (covered).
  - The other Deps builders are `shedrecipe/entries_simple.go`, which passes Deps through, and `testkit/envkit`. Leaving the field nil there is allowed and checks nothing (covered).
- **Finalize's new halt in its `Call` loop.**
  - The landingshed `doc.go`, the doc comment on `Call` and the overview paragraph are covered.
  - `PATTERN-landing` covers only pull-request review endings, so it is not forced.
  - The orch role files have no list of per-halt relays to update, so they are not forced.
- **`lym loom autorun-approve` verb.**
  - `cli.go` registers it, and the README command table and loomcli `doc.go` describe it (covered).
  - `docs/overview.md:1432` lists loom verbs, but it already omits `pr-continue` and `sampler-done`, so the new verb does not make it stale (not forced).
  - No help golden or test enumerates loom subcommands (none found).
- **lymdirs constants `AutorunApprovalDirName`, `AutorunApprovalFileName`, `AutorunApprovalLockName`.**
  - `autorunApprovalRecord` uses them (covered).
  - `PATTERN-lym-files` lists the directory (covered).
  - The shuttleengine tent guard covers it through the whole user-state directory: `tenterreach.go:82` appends `userStateDir` to the guarded paths (covered).
  - The package doc `internal/lymdirs/doc.go` is **not covered** (finding 1).
- **Shortened comments in `finalize.go` and `landingdeps.go`, and the file-length ratchet lowered from 1621 to 1620.**
  - The ratchet entry is tightened, not loosened (covered).
  - The removed "stays at Tier 1" claim was already stale, since the drift guard runs at `tiergate.Require(t, 0)` (`landingdeps_test.go:52`), so nothing true was lost (covered).
- **Commit messages and departures.**
  - The two `Loosened-Check:` trailers, on the allowlist and on `intentionallyNil`, name each check and the cause the check reported (covered).
  - No `Pattern-Departure:` trailer is present, and none is needed.
- **Declared PATTERN changes.**
  - The directive declares none, so there is nothing to check.

**Findings:**

1. **LOW, consistency.** `internal/lymdirs/doc.go:11-20` lists each directory under the per-user lym state directory, but not the new one. It has a line for each, such as "ReedIdentityDirName sits there too …" and "BrokerRunDirName sits there too …", and adds no line for `AutorunApprovalDirName`, so the package doc's list of per-user state directories is now incomplete. The evidence is `internal/lymdirs/doc.go` lines 11-20, and the new constant at `internal/lymdirs/dirs.go:+248-253` in diff 007. The fix is to add "AutorunApprovalDirName sits there too and holds the operator's autorun approvals, one directory per anchor."

**Tool calls:**
- Read `internal/lymdirs/doc.go`, and grepped which non-Go docs name `pr-continue`: the package doc and the doc files that list verbs were not in context.
- Grepped `docs/overview.md`, `PATTERN-landing` and the orch role files for verb and halt-relay mentions, and the tests for state-directory constants: needed to find readers of the new verb, halt and directory.
- Grepped `docs/overview.md`, `PATTERN.md` and `README.md` for state-directory and loom verb listings: needed to see whether a verb or directory list is now stale.
- Grepped the tests and config for anything that enumerates loom verbs: needed to find a help golden or fixture the new verb would force.

No throwaway repositories were created.
