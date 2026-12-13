---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Every prefix of a valued long option counts, not only prefixes of three characters or more, since git also accepts --ty, --t and --bl. A short cluster takes the next word only when its first valued letter (f or t) ends it; the proposed last-letter-is-f rule reads -f/tmp/conf as valued and skips the key after it. Git clone's -c is also read inside a cluster (-qc), and --config by any prefix (git clone -h shows no other option starting --co)."
  - id: F2
    disposition: fixed-differently
    reason: "A value counts only when the shell may split it. The proposed test of any $ or backquote also refuses a double-quoted value, which stays one word and cannot carry a key."
  - id: F3
    disposition: fixed-differently
    reason: "The stencil text also names unquoted git config options and option values, words before the subcommand and git clone settings, which F2 and F5 now make count."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "Every word before the subcommand is tested, not only the -C value, since --git-dir, --namespace and -c values split the same way. Only a value the shell may split counts, so git -C \"$x\" log no longer refuses a later push."
  - id: F6
    disposition: fixed-differently
    reason: "The proposed sentence is kept and followed by the option, global-word and clone-setting cases F2 and F5 added."
---

## What changed

- `internal/burlerengine/gitconfig.go` (new): the config-key reading, moved out of `cluster.go`, which the change pushed past the 1000-line cap.
  `readGitConfigArgs` reads `git config` words as git's parser does, and `cloneConfigValues` reads clone's `-c` and `--config`.
- `internal/burlerengine/shellwords.go`: `apply` also returns the words the shell may split at unexpanded text.
- `internal/burlerengine/cluster.go`: split values count in `git config` options, words before the subcommand and clone settings;
  the redirect rule's wording now covers unexpanded text as well as a named key.
- `internal/burlerengine/doc.go` and both burler stencils state the rule.
- `_lym/landing/summary.md`: test name (F4) and the behaviour above; `lym loom validate-description` passes.
- Commits: `3a1d17ef7` (F1, F2, F5, F6), `ad73bb393` (F3), `880c2d0a7` (self-check).
- Last gates: `lym gate test --guards` and `lym gate test --guards ./internal/burlerengine` pass.

Red checks, all in `TestFirstMutatingGitCommandScopesToForkRepositories` at tier 0:

- The rows added for F1, F2 and F5 failed against the unchanged code, each returning "" for the wanted push.
- `push after a config value held in a variable`, whose command F2 changed, failed with `readGitConfigArgs` returning every operand as a key.
- `push after quoted values the shell cannot split` failed before the quoting change.
- `push under a quoted list expansion` and `push under an unquoted variable holding another` failed with their lines in `expand` removed.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW (rule message and `pushRedirect` comment still name only a config key): fixed.
- fix-proposal, LOW (rule message names a key the command lacks): fixed, merged with the above.
- fix-proposal, LOW (a quoted value refuses later pushes): fixed.

Two of the reworded lines predate the split: the rule constant and the field comment.

## Disputed

## Deferred

## Rulings

## Outside the findings

Not fixed, and present before this change: `gitOperands` matches `git clone` options by exact spelling.
`git clone -qc a=b /srv/target /tmp/w` or `--conf a=b` therefore reads `a=b` as the source and records `/srv/target` as a repository the fork created,
so a later commit there passes the audit.
All three lenses noted it.
