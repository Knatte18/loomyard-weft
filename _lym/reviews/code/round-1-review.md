---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/burlerengine/cluster.go#gitConfigKeys
    summary: gitConfigKeys and cloneConfigValues place the key by exact option spellings only, so git's abbreviated long options (--fil, --rename-sec), a bundled short -f (-zf) and clone's --conf move an unresolved key out of the inspected position and the call passes
    fix: "In internal/burlerengine/cluster.go, make gitConfigKeys read options the way git's parse-options does. (1) Treat a word starting with -- and holding no = as a valued option when it is the full name, or a prefix of at least three characters after the dashes' first letter (for example --fil, --typ, --blo), of a name in gitConfigValuedOptions; git refuses an ambiguous abbreviation, so a prefix shared with a value-less option never runs. (2) Treat a short-option cluster, a word starting with a single - and longer than two characters, whose last letter is f as taking the next word as its value, as -zf does. (3) Set renames when any word of args is --rename-section or a prefix of it of at least --ren (git refuses --re as ambiguous with --remove-section and --replace-all). gitOperands is shared with the init, worktree, clone and push parsers, so do this in a config-only walk inside gitConfigKeys instead of changing gitOperands. In cloneConfigValues, read a word that is a prefix of --config of at least --con, alone or before =, as --config. Add rows to TestFirstMutatingGitCommandScopesToForkRepositories in internal/burlerengine/cluster_test.go, each after git init --bare /tmp/b.git && git init /tmp/r and before git -C /tmp/r push /tmp/b.git main, with that push as want: git -C /tmp/r config --fil x $k /srv/target; git -C /tmp/r config -zf x $k /srv/target; git -C /tmp/r config --rename-sec old $s. git 2.53.0 accepts --fil, --renam and -zf (checked read-only here and by the correctness fork in a throwaway repository); that --con is unique among git clone's options is unverified, as git clone's option list was not read."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/burlerengine/cluster.go#gitConfigKeys
    summary: an unresolved unquoted value of a git config valued option (-f $f, --type $t, --file=$f) may split into several words and carry the key, but gitConfigKeys skips it as a value and inspects a later word, so git config -f $f /srv/target passes when $f is .git/config remote.o.url
    fix: "In internal/burlerengine/cluster.go, extend the config case of gitInvocationMutates (line 310) so the call also counts when the value of any git config valued option holds a $ or a backquote: the word after a valued option, or the part after = of a --name=value word whose name is a valued option (with F1's prefix reading). Return those values from gitConfigKeys beside the keys, or add them in a second helper there, and test them with isUnexpandedShellWord. In internal/burlerengine/cluster_test.go, change the row \"push after a config value held in a variable\" (line 731) to the command git -C /tmp/r config user.email $e, keeping want \"\", so it still pins that an unresolved value after the key passes; add a row \"push after a config file option held in a variable\" with git -C /tmp/r config -f $f /srv/target before git -C /tmp/r push /tmp/b.git main, wanting that push. Unverified: that the changed row still fails once the key-only check is broken, since it was not run."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: contracts/stencils/burler/burler-fix-self-check.md:53
    summary: the fork rule in both burler stencils names only the literal remote., url., branch., include. and includeif. keys as making every later push break the rule, while the audit now also counts any git config, -c, --config-env or git clone -c or --config key it cannot resolve, a read such as git config --get $k included
    fix: "In contracts/stencils/burler/burler-fix-self-check.md line 53 and in the boilerplate of contracts/stencils/burler/burler-cluster-fan.md line 22, change \"or any git config key starting `remote.`, `url.`, `branch.`, `include.` or `includeif.`, every push breaks this rule\" to \"or any git config key starting `remote.`, `url.`, `branch.`, `include.` or `includeif.`, or any git config, `-c`, `--config-env` or git clone `-c` or `--config` key holding a `$` or a backquote the command does not resolve, every push breaks this rule\"."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: _lym/landing/summary.md:25
    summary: the change description says TestMutatingGitCommands gains the rows, but no such test exists; the rows are in TestFirstMutatingGitCommandScopesToForkRepositories
    fix: In _lym/landing/summary.md line 25, replace `TestMutatingGitCommands` with `TestFirstMutatingGitCommandScopesToForkRepositories`.
  - id: F5
    severity: LOW
    class: design
    origin: handler
    location: internal/burlerengine/cluster.go#parseGitInvocation
    summary: an unresolved unquoted -C value may split and carry a global -c, as in git -C $x push /tmp/b.git main with $x set elsewhere to /tmp/r -c url./srv/target.insteadOf=/tmp/b.git, and the push passes because the destination is an absolute path inside a created repository
    fix: "In parseGitInvocation in internal/burlerengine/cluster.go, in the -C branch (line 689), set invocation.redirectsPush when isUnexpandedShellWord(args[i]) holds for the -C value, so a push in that invocation counts under rulePushAfterRedirectKey. Add a row to TestFirstMutatingGitCommandScopesToForkRepositories: commands git init --bare /tmp/b.git and git -C $x push /tmp/b.git main, wanting the second. This also makes a later push in the same fork count; that no existing row pushes after an unresolved -C and expects a pass was checked against rows 586-803 only."
  - id: F6
    severity: NIT
    class: consistency
    origin: handler
    location: internal/burlerengine/doc.go:298
    summary: the added package-doc sentence says an unresolved key is one built from a variable the command did not set, or substituted, but the code counts any key still holding a $ or a backquote, such as a set variable whose unquoted value holds whitespace, which expand leaves as written
    fix: "In internal/burlerengine/doc.go line 298, replace the sentence with: A key still holding a $ or a backquote after the audit's variable expansion counts too, since it may name any key."
---

### [MEDIUM] Abbreviated and bundled git config options hide an unresolved key

**Location:** `internal/burlerengine/cluster.go:634` (`gitConfigKeys`), `cluster.go:649` (`cloneConfigValues`)
**Issue:** `gitConfigValuedOptions` and the `--rename-section` check match exact spellings.
git 2.53.0 accepts `--fil` for `--file`, `--renam`/`--rename-sec` for `--rename-section`, and `-zf x` as `-z -f x` (confirmed read-only by the handler and in a throwaway repository by the correctness fork).
So `git config --fil x $k /srv/target` reads `x` as the key, and `git config --rename-sec old $s` inspects only `old`; both pass, and a later push into a created repository is let through.
This is the answer key's "a git config whose key stays unresolved" still passing.

### [MEDIUM] A split option value carries the key past gitConfigKeys

**Location:** `internal/burlerengine/cluster.go:635`
**Issue:** `expand` leaves an unknown `$f` as one word, and `gitOperands` skips it as `-f`'s value.
The shell splits it: the correctness fork checked that `f="y user.email"; git config -f $f v2` writes `email = v2` to `y`.
So `git -C /tmp/r config -f $f /srv/target` with `$f` set elsewhere to `.git/config remote.o.url` sets a redirect key, while the audit reads `/srv/target` as the key and passes.
The row at `cluster_test.go:731` pins the `-f $f` shape as passing.

### [LOW] Fork rules in the burler stencils omit unresolved keys

**Location:** `contracts/stencils/burler/burler-fix-self-check.md:53`, `contracts/stencils/burler/burler-cluster-fan.md:22`
**Issue:** The rule a fork follows lists only the literal key prefixes; a fork that reads `git config --get $k` now has every later push refused without the rule telling it so.

### [LOW] Change description names a test that does not exist

**Location:** `_lym/landing/summary.md:25`
**Issue:** `cluster_test.go` has no `TestMutatingGitCommands`; its test functions are at lines 35, 416, 578 and 824, and the new rows sit in `TestFirstMutatingGitCommandScopesToForkRepositories` (lines 701-735).

### [LOW] An unresolved -C value can carry a global -c

**Location:** `internal/burlerengine/cluster.go:689`
**Issue:** The focus asked whether an unresolved value of `-C` can move a key out of the inspected position.
It can: `-C` consumes `$x` as the directory, and the shell's split `-c` reaches git while `redirectsPush` stays false.
The push then passes on its absolute destination inside a created repository (`pushMutates`, `cluster.go:392-399`).
Kept LOW: the key reaches git through a global option rather than a `git config` key word, at the edge of the answer key's wording.

### [NIT] Package doc narrower than the code

**Location:** `internal/burlerengine/doc.go:298`
**Issue:** The doc sentence ties an unresolved key to an unset or substituted variable; `isUnexpandedShellWord` counts any `$` or backquote left after expansion, which also covers a set variable whose unquoted value expand leaves as written.
The `mutatingGitCommands` comment at `cluster.go:198` states the rule correctly.

## Rejected

- The correctness fork's case of a single-quoted or escaped `$k` key counting: the fork itself judged it correct, since over-counting an invalid literal key is harmless and conservative.
- The `gitInvocation.redirectsPush` field comment (`cluster.go:672`): it says the option named a key that "can change where a push goes", which still holds for an unresolved key that may.
- Missing test rows for the subcommand form `rename-section`, the `--config-env $k=` spellings and clone `-c $k=`: the rubric makes a missing test for a single case no finding, and the correctness fork ran each of them as correct.
- Scope: the `-c`, `--config-env` and clone changes trace to the goal's unresolved config key through the existing route the `mutatingGitCommands` doc names (code-scope lens); no unrequested scope.
- Merge danger: `two-way` with blast radius `burlerengine` holds; the diff tightens an in-process audit and changes no record format, config meaning or data.
