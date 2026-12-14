---
verdict: BLOCKING
findings:
  - id: F19
    severity: BLOCKING
    class: design
    location: "_lym/plan/08-gitshim-run.md:13"
    summary: "Plan conflict at begin-batch 08: card 8 creates TestMain, which card 7 already landed in internal/gitshim/testmain_test.go running tmuxkit.Main, and the card's replacement text drops that call and does not order the shim dispatch ahead of it."
    fix: "In card 8, remove the plan:internal/gitshim_test#TestMain line from Create and add internal/gitshim_test#TestMain under Edit. Rewrite the TestMain paragraph of Test: card 7 created internal/gitshim/testmain_test.go, whose TestMain calls os.Exit(tmuxkit.Main(m)); this card edits it. First, when the binary's first argument is the shim's marker, it exits with gitshim.Run over the remaining arguments; this dispatch comes before tmuxkit.Main, which exits 2 on a positional first argument. Otherwise it calls gitkit.HermeticGitEnv() and then os.Exit(tmuxkit.Main(m)). The file's header comment changes with it. Checked with validate-plan --overlay together with F20's target changes: the create-already-exists finding goes and no new blocking finding appears."
  - id: F20
    severity: BLOCKING
    class: design
    location: "_lym/plan/08-gitshim-run.md:55"
    summary: "Card 8's new code fails two repo-wide guard tests and the card lists neither allowlist: run.go would hold --show-toplevel and a working-directory read, which TestEnforcement bans outside lymcwd (PATTERN-cwd-resolution), and the new root command has no sandbox coverage entry."
    fix: "In card 8: (1) state in Intent that Run reads the working directory with lymcwd.Getwd(), and add internal/lymcwd#Getwd under Uses. (2) Add internal/lymcwd#enforcementAllowlist under Edit, and state the entry: key internal/gitshim/run.go, reason that the shim reads the toplevel of the repository a call names, in the same read as its common dir (D3), to compare it with LYM_WORKTREE, and resolves no lym root. Keep --show-toplevel; do not swap in another rev-parse flag to get past the scan. (3) Add cmd/lym#excludedModules under Edit, and state the entry: key gitshim, reason that a tented session's shim script is its one caller and a forwarded call needs a tent and a creel daemon, which no sandbox scenario builds; exercised by internal/gitshim's and internal/creelcli's own tests. Checked with validate-plan --overlay together with F19's move: no new blocking finding."
prior:
  - id: F16
    status: resolved
    answer: "Card 4 edits hostRunReason and leaves moveOwnRef; the landed constant in internal/fabricengine/hostgit.go is HostReflogMark plus a colon and a space."
  - id: F17
    status: resolved
    answer: "Card 4 reads the own branch through LoadConfig, ConfigDirs and NewTopology, as internal/fabricengine/hostgitrequest.go does. Keeping Open under Uses is right: the card's test calls fabricengine.Open for MergeContinue."
  - id: F18
    status: resolved
    answer: "IsCommit takes a RepoAt in card 7, in internal/gitshim/read.go and in card 8's realLookups; --soft, --hard and a trailing bare -- forward as the commit form, and TestRead holds the rows."
---

### [BLOCKING] Card 8 creates a TestMain that already exists

**Location:** `_lym/plan/08-gitshim-run.md:13`, and the `TestMain` paragraph under **Test.**

**Issue:** `.lym/implementer/plan-conflict.md` reports `create-already-exists` on `plan:internal/gitshim_test#TestMain`,
and `lym loom validate-plan --overlay` with `{}` still reports it as blocking.
`internal/gitshim/testmain_test.go:13` holds the function, and it calls `tmuxkit.Main`.
The card calls the file new and names only `gitkit.HermeticGitEnv()` and the marker dispatch.
`PATTERN-test-isolation` requires every `TestMain` to call `tmuxkit.Main`,
and to dispatch a helper role before that call, since it exits 2 on a positional first argument
(`internal/testkit/tmuxkit/reexecguard.go`).

### [BLOCKING] Card 8's code trips two guard tests it does not account for

**Location:** `_lym/plan/08-gitshim-run.md:55` (the `realLookups` reads), and **The verb.**

**Issue:** Card 8 plans `rev-parse ... --show-toplevel` and a read of the working directory in `internal/gitshim/run.go`.
`TestEnforcement` (`internal/lymcwd/enforcement_test.go:136`) fails on `--show-toplevel` or `os.Getwd`
in any production file outside its allowlist,
and `PATTERN-cwd-resolution` bans both outside `lymcwd`.
The card lists neither `lymcwd.Getwd` nor an allowlist entry.
I judge an allowlist entry enough, with no PATTERN change:
the list already admits reads that resolve no lym root, and D3 asks for this read.

The same gap covers `TestSandboxCoverage_AllModulesCoveredOrExcluded` (`cmd/lym/sandbox_coverage_test.go`).
It requires every root command, hidden ones included, to have a `**Covers:**` tag or an `excludedModules` entry;
it skips only `completion` and the shortcuts.
Card 8 adds `gitshim` to the root and plans neither.
That half concerns text unchanged since the previous round;
it is filed here as one finding about the card not accounting for the guards its code meets.

## Focus answers

- **Lookups and `--git-dir`/`--work-tree`.**
  `Alias`, `Repo` and `IsCommit` take a `RepoAt` in `internal/gitshim/read.go`, and card 8's `realLookups` hands both options on.
  The signatures agree.
- **A ref-moving reset that still passes.**
  `--soft`, `--hard` and a commit followed by a bare `--` are forwarded.
  One form passes: `git reset --pathspec-from-file <empty file> HEAD~1`, since `readReset` returns `Pass`
  on two positionals (`internal/gitshim/read.go:667`) ahead of its unknown-flag refusal.
  That git then moves the branch is from my knowledge of git's source and was not run.
- **`TestRead` rows.**
  They reach the `--git-dir` resets and both trailing `--` forms.
- **Reflog mark and own branch.**
  Both match the code and the two added entries of 2026-12-14.
- **Added entries.**
  Both entries of 2026-12-14 appear in card 4.

## Below this round's bar

Seen and not filed, since an incremental round takes new findings only at `BLOCKING` on changed text:

- The `reset --pathspec-from-file` pass under **Focus answers**, which is on done card 7 and needs a contrived empty file.
- Card 8 names no way forward for an empty commit message or for a `Rev` that resolves to no commit;
  the decision record's `PATTERN-refusal-way-forward` constraint covers every shim refusal.
- A sole `reset` argument naming both a revision and a file is forwarded as the commit form;
  git refuses it as ambiguous (from knowledge of git's source, not run).
