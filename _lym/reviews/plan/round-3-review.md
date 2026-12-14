---
verdict: BLOCKING
findings:
  - id: F16
    severity: BLOCKING
    class: scope
    location: _lym/plan/04-fabricengine-host-git-request.md#HostReflogMark
    summary: "Card 4 does not carry the added entry `Card 4 builds the reflog mark into hostRunReason`: it still edits `moveOwnRef` to replace a literal that function does not hold. `moveOwnRef` (internal/fabricengine/destroy.go) takes its reason as a parameter, and the literal is `const hostRunReason` in internal/fabricengine/hostgit.go."
    fix: "In card 4, under **Edit:** replace `internal/fabricengine#moveOwnRef` with `internal/fabricengine#hostRunReason`. Rewrite the **The mark.** paragraph: `HostReflogMark` holds `lym host run`; `hostRunReason` in internal/fabricengine/hostgit.go becomes `HostReflogMark + \": \"`, so the text the trusted reflog keeps and the text every host ref move writes come from one constant; `moveOwnRef` stays as it is; the trusted reflog then also lists the own branch's moves made by the host merge-in and by webster's host reset, which D6 counts, since the host wrote them. In **ImpactSummary:** replace the `moveOwnRef` clause with: `hostRunReason` keeps its text through the constant. Checked with validate-plan --overlay together with F17's swap: no new blocking finding."
  - id: F17
    severity: BLOCKING
    class: scope
    location: _lym/plan/04-fabricengine-host-git-request.md#ReadHostGitFacts
    summary: "Card 4 does not carry the added entry `Card 4 reads the own branch through NewTopology`: it still says to `Open` the pair at l and then call `PairOwnBranch`. `PairOwnBranch` is a method of `*Topology`, which the landed host entries build with `NewTopology(cfg)` (hostreset.go, hostmerge.go), not from the `*Fabric` that `Open` returns."
    fix: "In card 4, under **Uses:** replace `internal/fabricengine#Open` with `internal/fabricengine#LoadConfig`, `internal/fabricengine#ConfigDirs` and `internal/fabricengine#NewTopology`. In **The facts.**, rewrite the `OwnName`, `OwnTip` bullet: read the pair's branch as the landed host entries do, `LoadConfig(ConfigDirs(l))`, then `NewTopology(cfg).PairOwnBranch(l, l.WorktreeName)`, with no HEAD read and no `Open` of the pair; the `OwnRefusal` sentence stays. Checked with validate-plan --overlay together with F16's swap: no new blocking finding."
  - id: F18
    severity: BLOCKING
    class: design
    location: _lym/plan/07-gitshim-reading.md#Read
    summary: "Card 7's commit-or-path choice passes a ref-moving reset in the code store to the real git. `IsCommit(dir, rev)` gets no `--git-dir`, so `git --git-dir=<code store> reset --soft HEAD~1` run outside every repository reads HEAD~1 as a path and passes, although the card says such a call is never passed. A commit followed by a bare `--` (`git reset --hard HEAD~1 --`) is also called the path form, though git takes it as the commit form and moves the branch. Card 8's `IsCommit` read has the same gap."
    fix: "In card 7, make the lookup `IsCommit(at RepoAt, rev) bool`, so it reads the repository the call names, and in card 8 have `realLookups`' `IsCommit` hand on `--git-dir` and `--work-tree` as `Repo` does. In card 7's `reset` bullet, state: with `--soft` or `--hard` the positional is always the commit (git takes no path with them); a commit followed by `--` with nothing after it is the commit form; the path form is a reset that names at least one path. Add to `TestRead`'s rows: `--git-dir=<code store> reset --soft HEAD~1` from outside every repository refused, naming `--git-dir`, with `IsCommit` faked to answer true only for a `RepoAt` holding that `--git-dir`; and `reset --hard HEAD~1 --` forwarded as a hard reset. No target changes. Unverified: git's handling of a commit followed by a bare `--` is from the git-reset synopsis, which asks for a pathspec in the path form, and from knowledge of git's source; it was not run."
prior:
  - id: F14
    status: resolved
  - id: F15
    status: resolved
---

Both of round 2's fixes hold.
Card 4 carries neither of the two entries added on 2026-12-14 that amend it, and card 7's reset reading has a hole.

The focus questions:

- **Real git.**
  `RealGit` and `StripGitShimDirs` skip a shim by the script's header, whatever root the process resolves.
  The writer (card 9) and the reader (card 1) share `GitShimScriptHeader`,
  and card 2's moved and unset state-home rows reach the header skip.
  The unwrapped spawns card 2 lists are the ones `internal/gitexec` has, and the wrapped runs are host-side.
- **Repository lookup.**
  A bare repository, another repository's git directory and a directory outside every repository pass.
  `rev-parse` run inside this hub's git directory and an admin dir under it prints the common dir first and exits 128,
  as card 8 assumes.
  The one way found for a code store call to pass on an empty lookup answer is F18.

`lym loom validate-plan --overlay` with `{}` reports only informational findings.

### [BLOCKING] Card 4 still edits `moveOwnRef` for the reflog mark

**Location:** `_lym/plan/04-fabricengine-host-git-request.md`, **Edit:**, **The mark.** and **ImpactSummary:**

**Issue:** The amending entry `Card 4 builds the reflog mark into hostRunReason` names this card, and the card is unchanged.
It says "`moveOwnRef` builds its reason from the constant in place of its literal `lym host run`".
The literal is `const hostRunReason = "lym host run: "` in `internal/fabricengine/hostgit.go`;
`moveOwnRef` receives a `reason` argument and holds no literal.

### [BLOCKING] Card 4 reads the own branch through `Open`

**Location:** `_lym/plan/04-fabricengine-host-git-request.md`, **Uses:** and **The facts.**

**Issue:** The amending entry `Card 4 reads the own branch through NewTopology` names this card, and the card is unchanged.
It says "(`Open` the pair at l, then `PairOwnBranch(l, l.WorktreeName)`)".
`internal/fabricengine/hostreset.go` and `hostmerge.go` call `NewTopology(cfg).PairOwnBranch`.

### [BLOCKING] A ref-moving reset passes the shim as the path form

**Location:** `_lym/plan/07-gitshim-reading.md`, the `reset` bullet and `Lookups`; `_lym/plan/08-gitshim-run.md`, `realLookups`

**Issue:** `Repo` takes the call's `--git-dir` and `--work-tree`, so the call routes as the code store's.
`IsCommit` takes the directory alone.
With `--git-dir` and no work tree git takes the current directory as the toplevel,
so the passed reset runs against the code store's HEAD from wherever it was started,
and with `--git-dir` naming the common dir that is the prime's branch.
D4 refuses a forwarded subcommand given `--git-dir`, and D6's floor and history rules exist only in the broker.
No card of this plan takes away the policy's write grant on `refs`, so the real git's write succeeds.

The bare `--` half sits in the `reset` bullet, which round 2's fixes did not change.
It is part of this finding because the same sentence decides both and one edit closes them.

## Rejected

Seen and not raised, since an incremental round admits only BLOCKING findings and these rank below that:

- Card 7 says a `!` alias passes "since its shell command reaches the shim again".
  git puts its exec path first on PATH for a shell alias: `git -c alias.probe='!command -v git' probe`
  answers `/usr/lib/git-core/git`, so those git calls skip the shim.
- `filter-branch` is in card 7's refused list but is no git 2.53.0 builtin,
  and the card's flow passes a non-builtin that is no alias.
- With `HOME`, `XDG_STATE_HOME` and `LYM_STATE_HOME` all unset and `LYM_CODE_STORE` kept,
  the shim's `rev-parse` fails in `gitexec.HooksDir` before git starts, so a listed subcommand runs nothing
  in any repository, a scratch one included.
  No shim is reached.
