---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed-differently
    reason: "The hook goes through fabricengine's existing writeFileAtomically (same-directory CreateTemp, Chmod, Rename, temp removed on failure), which now takes the file mode, instead of a second inline copy of that sequence in hook.go; gitexclude.go passes 0o644 as before."
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
---

# Round 1 fixer-report

F4 is `decision`-class and left to the parent.

## Changes

Commits on the branch, in order:

- `cd646eca2` gitexec: fix F1, F2, F6, F7, F8, F10.
  - F1: `programKey` guards with `at < 0`, so `filter..clean` and `merge..driver` are overridden.
    New row `AnEmptyNamedFilterOrMergeDriverIsOverridden`.
  - F2: `required` dropped from `neutralFilterValues`.
    Before applying it, I checked the unverified premise in a throwaway repository with git 2.53:
    `-c filter.x.clean=` on a required filter fails `git add` with `fatal: a.e: clean filter 'x' failed`.
    The filters row now uses an operator `process`, so it no longer trips F7, and it wants no `required` override.
    `confine_unix_test.go`'s evil filter is no longer required.
    doc.go says the filter's `required` is kept and the call fails.
  - F6: PATTERN.md and the background's opening line now say "has the program-running keys gitexec's package doc lists overridden".
    The Rule line says the same, and it now names "the unconfined spawns `gitexec`'s package doc names" in place of "but a `git config` call".
    The README, the study outcome, doc.go and the `runCoreWithin` doc are reworded as proposed.
    doc.go and the `runCoreWithin` doc now name the `--version` probe, the config listing and `remote get-url`.
  - F7: `repositoryOverrides` refuses a repository `filter.<x>.process` when no trusted scope sets that key and a trusted scope sets the filter's clean or smudge.
    The error names the key and says to remove it from the repository's config.
    The premise is confirmed in the same throwaway repository: `-c filter.x.process=` with a trusted clean fails `git add`.
    New `wantErr` row `ARepositoryProcessOverTheOperatorsCleanIsRefused`.
  - F8: `configEntry.hasValue` comes from `strings.Cut`'s `found`.
    `keyState.trusted` keeps the whole trusted entry, and `add` emits `-c key` for a valueless one.
    New `valueless` helper and row `AValuelessOperatorEntryIsPassedOnWithNoValue`.
    I checked that git reads `-c core.bare` as true, and that the `-z` listing prints a valueless key with no newline.
  - F10: dropped the "only `gitexec` builds those overrides" clause.
    `TestRun_StartsNoProgramTheRepositoryNames`'s doc names `PATTERN-gitrepo-client-boundary`.
- `1b317b971` gitexec: fix F3.
  `overridesFor` resolves the worktree top once with `dotgit.FindRoot` and falls back to `cwd`.
  `candidateConfigFiles` takes the geometry, and `configFiles` joins a relative origin to the top.
- `129ea8f0c` sandbox: fix F5.
  F16 is rewritten for the hook in `<per-user lym state dir>/git-hooks`.
  Variations (a)-(c) and the `post-checkout.user` checks are gone.
- `59be377fc` fabricengine: fix F9, fixed differently as the frontmatter says.
  The `hook.go` allowlist entry's Why in `cmd/lym/uncontainedwrite_test.go` now names the same-directory CreateTemp+Rename.
- `bea23bf60` gitexec: self-check fixes, listed under Self-check.
- F11: `_lym/landing/summary.md` gains a Design decisions bullet.
  It says that no hook but lym's post-checkout runs, global `core.hooksPath` and git-lfs hooks included, so a lym push uploads no LFS objects.
  A second bullet covers the kept `required` (F2) and the `process` refusal (F7).
  `lym loom validate-description` passes, and the file is left uncommitted under `_lym`.

Gate: `lym gate test ./internal/gitexec ./internal/fabricengine ./cmd/lym --tier 0,1` gave 678 passed, 0 failed.
Only comment changes came after that run; `go vet` and `lym loom lint-comments` pass on them.

Red-check: in one run, I broke all four covered sites in `confine.go` together.
They were `at <= 0`, `"required": "false"` added back, the process refusal disabled and the valueless branch disabled.
`lym gate test ./internal/gitexec --tier 0 -- -run TestRepositoryOverrides` then failed exactly these subtests:
`RepositoryFiltersRunNothingAndKeepTheOperatorsValues`, `ARepositoryProcessOverTheOperatorsCleanIsRefused`, `AValuelessOperatorEntryIsPassedOnWithNoValue` and `AnEmptyNamedFilterOrMergeDriverIsOverridden`.
After restoring, `git diff` was empty.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, MEDIUM: the summary's key list and neutral-value line still named `required`. Fixed as proposed: `|required` and "with `required=false`" are removed.
- fix-code-consistency, LOW: the `confinedArgs` doc still said "each program-running key". Fixed as proposed: it now names the key families.
- fix-code-consistency, LOW: `confine.go`'s file header claimed no repository program runs. Fixed as proposed: it now points at the key list in the package doc.
- fix-proposal, MEDIUM: F2's text named only the commit side, but a required filter with no command also fails every checkout.
  Fixed as proposed: doc.go and the summary now say so, naming git-crypt and `git lfs install --local`.

## Disputed

None.

## Deferred

None.

## Rulings

None reached this round.
