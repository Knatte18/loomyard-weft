---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/gitexec/confine.go#programKey
    summary: "A filter or merge driver with an empty name (`[filter \"\"]` or `[merge \"\"]`, listed as `filter..clean` or `merge..driver`) is never overridden, because `at <= 0` rejects the empty subsection; `.gitattributes` `filter=` or `merge=` then runs the repository's program under lym's git."
    fix: "In `programKey`, change the guard after `at := strings.LastIndex(rest, \".\")` from `if at <= 0` to `if at < 0`, so a key with an empty subsection such as `filter..clean` or `merge..driver` reaches the `filter` and `merge` cases. Add a row to `TestRepositoryOverrides` in internal/gitexec/confine_test.go with a local `filter..clean` and a local `merge..driver`, wanting `-c filter..clean=` and `-c merge..driver=git merge-file --marker-size=%L %A %O %B`."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gitexec/confine.go#neutralFilterValues
    summary: "Overriding a repository filter's `required` to false turns a required filter (git-crypt, `git lfs install --local`) into a silent pass-through, so lym's commits store and push unfiltered content instead of failing."
    fix: "Remove the `\"required\": \"false\"` entry from `neutralFilterValues`, so `programKey` no longer overrides `filter.<x>.required`. The repository's `required=true` then stays, and an emptied clean or smudge fails the git call loudly instead of passing content through. In the `RepositoryFiltersRunNothingAndKeepTheOperatorsValues` row of internal/gitexec/confine_test.go, drop `-c filter.evil.required=false` and `-c filter.lfs.required=true` from `want`. In internal/gitexec/confine_unix_test.go, stop the evil filter from being required, so the test still runs. Update the doc.go sentence that says a filter that does nothing stands in. Unverified: that git dies when a required filter's command is empty. I read it from git's `convert_to_git`, which dies when `apply_filter` returns 0 and the driver is required, but did not run it."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gitexec/repoconfig.go#configFiles
    summary: "git prints a relative origin such as `file:.git/config` against the worktree top, but `configFiles` joins it to `cwd`, so for a call run in a subdirectory the include targets are stamped at the wrong paths and a later edit of an included file goes unnoticed."
    fix: "In `overridesFor`, resolve the worktree root once with `dotgit.FindRoot(cwd)` (dotgit is already imported in repoconfig.go) and pass it to `configFiles` in place of `cwd`, falling back to `cwd` when FindRoot fails. `candidateConfigFiles` can take the same root and geometry rather than calling FindRoot itself. Join a relative origin to that root."
  - id: F4
    severity: MEDIUM
    class: decision
    origin: handler
    location: internal/areaengine/ruleset.go#Ruleset
    summary: "Inside a closed area, LYM_STATE_HOME is the host's state base, and the area grants only the `hubs` and `claude-accounts` directories under it. `<state>/lym/git-hooks` is unreachable there, so lym's own post-checkout hook neither installs nor runs, and every add or clone logs an install failure."
    fix: "Two choices for the run's parent. (a) Accept that lym's drift-warning hook does not run inside a closed area, and say so in internal/gitexec/doc.go and the PATTERN background. (b) Add a derived read and exec grant, never write, on `filepath.Join(userStateDir, lymdirs.GitHooksDirName)`: a new `Geometry` field set in internal/areacli/geometry.go and added in `Ruleset`. Then have the host-side `lym area start` call `fabricengine.InstallPostCheckoutHook` before the area boots. A write grant would let a process in the area plant a hook that the host's lym git then runs. Unverified: whether git prints its ignored-hook hint on every hook-running call when the hook file exists but Landlock denies access to it."
  - id: F5
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: tools/sandbox/SANDBOX-FABRIC-SUITE.md:525
    summary: "Sandbox suite F16 still has the tester confirm that an operator hook moves to `post-checkout.user`, that a plain `git checkout` runs fabric's warning, and that the hook lands where `core.hooksPath` points; the diff removed all three."
    fix: "Rewrite F16 (lines 525-545) for the new behaviour. After `clone` or `add`, `<per-user lym state dir>/git-hooks/post-checkout` holds fabric's script and is executable. `lym fabric checkout` onto a diverged branch prints the warning, and `lym fabric checkout feature` keeps it out of its JSON. An executable hook in `<warp>/.git/hooks/` or under a repository `core.hooksPath` is left in place and never runs under lym's git. Drop variations (a)-(c) and the `post-checkout.user` checks."
  - id: F6
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-gitrepo-client-boundary.md:3
    summary: "The new rule says every git child runs no program the repository's config names, and the study and README outcomes say the same. The code overrides a fixed key set that the package doc bounds (upload-pack, the `ext::` rewrite, and more), and `listConfig`, `configuredURL` and `probeGitVersion` also start git unconfined."
    fix: "Word the claim as what the code does. In PATTERN.md's entry and the background's first paragraph and Rule line, replace `runs no program the repository's config names` with `has the program-running keys gitexec's package doc lists overridden`. In docs/research/README.md, replace `none of the repository's config programs` with `none of the repository's hooks, filters, merge drivers, ssh commands, credential helpers or signing programs`. In the study's `outcome:`, replace `overrides each program-running key the repository's config sets` with `overrides the ssh command, signing programs, filters, merge drivers and credential helpers the repository's config sets`. In internal/gitexec/doc.go and the runCoreWithin doc in gitexec.go, name the unconfined spawns: a `git config` call, the config listing, the `remote get-url` URL read and the `--version` probe."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gitexec/confine.go#repositoryOverrides
    summary: "When the repository sets only `filter.<x>.process` and a trusted scope sets that filter's clean or smudge, the override `filter.<x>.process=` still counts as a process to git, which then skips the trusted clean; with `required=true`, every add of a matching path dies."
    fix: "In `repositoryOverrides`, when a repository scope sets `filter.<x>.process`, no trusted scope sets that key, and a trusted scope sets `filter.<x>.clean` or `filter.<x>.smudge`, return an error like the `=` refusal. It should name the filter and the way forward: remove `filter.<x>.process` from the repository's config. Add the case as a `wantErr` row in `TestRepositoryOverrides`. Unverified: that no `-c` value makes git treat process as unset."
  - id: F8
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gitexec/confine.go#repositoryOverrides
    summary: "A trusted entry written with no value (implicit true, such as a bare `required` line under a global filter) is listed with no newline, parsed as value \"\" and re-emitted as `-c key=`, which git reads as false."
    fix: "Add a `hasValue bool` to `configEntry`, set in `parseConfigList` from the `found` result of `strings.Cut`. Carry it through `keyState` and the trusted helpers, and have `add` emit `-c key` (no `=`) for a valueless entry; git reads `-c key` as true. Add a valueless global row to `TestRepositoryOverrides`; the `listing` helper needs a form that writes no newline."
  - id: F9
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/fabricengine/hook.go#InstallPostCheckoutHook
    summary: "The hook is now one shared file that every lym git in every repository runs, and the install rewrites it in place, so a concurrent checkout can run a truncated script."
    fix: "Write the script to a temp file in hooksDir with `os.CreateTemp(hooksDir, \".post-checkout-*\")`, chmod it 0o755, and `os.Rename` it onto hookPath, as internal/fabricengine/gitexclude.go replaces its file. Remove the temp file on a failed write. Update the hook.go entry's Why in cmd/lym/uncontainedwrite_test.go to name the same-directory CreateTemp and Rename."
  - id: F10
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-gitrepo-client-boundary.md#Repository programs
    summary: "The Repository programs rule is marked (test), but no test enforces its clause that only gitexec builds the overrides, and the behaviour test does not name the entry as the other enforcers of this entry do."
    fix: "Drop the clause `; only gitexec builds those overrides` from the Rule line, which leaves what internal/gitexec/confine_unix_test.go drives. Name `PATTERN-gitrepo-client-boundary` in that test's doc comment, as cmd/lym/gitrepoboundary_test.go does."
  - id: F11
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md#Design decisions
    summary: "The change description says lym's hook now runs on every checkout lym makes. It does not say that every other hook stops running under lym's git, including the operator's global `core.hooksPath` hooks and a repository's git-lfs pre-push, so lym's pushes no longer upload LFS objects."
    fix: "Add a bullet to `## Design decisions` in _lym/landing/summary.md. It says that lym's git runs no hook but lym's own post-checkout: the repository's hooks, a global `core.hooksPath` and tools such as git-lfs that install pre-push or post-checkout hooks no longer run on lym's commits, checkouts and pushes. LFS objects therefore are not uploaded by a lym push."
---

### [BLOCKING] An empty-named filter or merge driver escapes the overrides

**Location:** internal/gitexec/confine.go#programKey

**Issue:** For `filter..clean`, `rest` is `.clean` and `strings.LastIndex(rest, ".")` is 0, which the `at <= 0` guard rejects, so the key is not overridden.
I confirmed it with git 2.53 in a scratch repository: a local `filter..clean` with `*.e filter=` in `.gitattributes` ran the clean program on `git add`, and `git config --list` lists the key as `filter..clean`.
The code-correctness fork showed the same for `merge..driver` on a merge.
The goal asks that no filter or merge driver named by `.gitattributes` comes from the repository's config, and this is a full bypass of that.

### [MEDIUM] A required repository filter becomes a silent pass-through

**Location:** internal/gitexec/confine.go#neutralFilterValues

**Issue:** `required=false` with an empty clean and smudge makes git commit content unfiltered.
git-crypt writes its filter, `required` included, into the local config.
After this change, a lym commit in such a repository stores and pushes plaintext with no error.
Failing the call keeps the goal and loses no data.

### [MEDIUM] Include targets are stamped at the wrong path for a subdirectory cwd

**Location:** internal/gitexec/repoconfig.go#configFiles

**Issue:** I confirmed that `git config --list --show-origin`, run in `sub/`, prints `file:.git/config`, a path relative to the worktree top.
`configFiles` joins it to `cwd`, giving `sub/.git/config`, so the include target is resolved under `sub/`.
That stamp is of an absent file that stays absent, so a later edit of the real included file is never noticed for that cwd.

### [MEDIUM] lym's hook neither installs nor runs inside a closed area

**Location:** internal/areaengine/ruleset.go#Ruleset

**Issue:** `areaengine.Env` hands the area the host's state base as LYM_STATE_HOME, so `gitexec.HooksDir()` resolves to the host's `<state>/lym/git-hooks`.
`Ruleset` grants nothing there: its derived paths are `geom.HubDir` (`hubregistry.HubDir`, the `hubs` directory, read) and `geom.ClaudeAccountsDir`.
The grants file adds no path under the state directory either.
So inside an area, `InstallPostCheckoutHook` fails its `MkdirAll`, `runHookInstall` logs a warning on each add or clone, and git cannot reach the hook.
Before the change, the hook lived in the repository's hooks directory inside the hub root, which the area grants.
The fix is either to accept the loss or to add a read-only grant with a host-side install; that choice is the parent's.

### [MEDIUM] Sandbox suite F16 describes the removed chaining

**Location:** tools/sandbox/SANDBOX-FABRIC-SUITE.md:525

**Issue:** F16's variations (a)-(c) check `post-checkout.user`, a plain `git checkout` printing the warning, and the hook landing under `core.hooksPath`. The diff removes all three, so a tester following F16 now reports failures.

### [MEDIUM] The rule and study outcomes claim more than the code overrides

**Location:** pattern/PATTERN-gitrepo-client-boundary.md:3

**Issue:** The new PATTERN text says every git child "runs no program the repository's config names".
The README says "none of the repository's config programs", and the study says "overrides each program-running key the repository's config sets".
The package doc lists keys left alone, `remote.<name>.uploadpack` and an `ext::` rewrite among them, and the change description adds `core.askPass` and `core.alternateRefsCommand`.
The "every child but a `git config` call" wording in doc.go and in the `runCoreWithin` doc also leaves out three spawns: the config listing, `remote get-url` and `--version`.

### [LOW] An emptied `process` disables the operator's own clean filter

**Location:** internal/gitexec/confine.go#repositoryOverrides

**Issue:** git uses a filter's clean or smudge only when its `process` is unset, and `-c filter.<x>.process=` sets it to an empty string. The fork reproduced `fatal: c.p: clean filter 'lfsish' failed` with a trusted clean and `required=true`.

### [LOW] A valueless trusted entry is re-emitted as false

**Location:** internal/gitexec/confine.go#repositoryOverrides

**Issue:** `parseConfigList` drops the difference between a key with no value and one with an empty value. `add` then writes `key=`, which flips an implicit true to false.

### [LOW] The shared hook is rewritten in place

**Location:** internal/fabricengine/hook.go#InstallPostCheckoutHook

**Issue:** `os.WriteFile` truncates the file and then writes it. Every lym git in every repository now runs that one file, so an upgrade that races a checkout can run a partial script.

### [LOW] The (test) tag covers a clause no test enforces

**Location:** pattern/PATTERN-gitrepo-client-boundary.md#Repository programs

**Issue:** Nothing scans for another package building git overrides. `confine_unix_test.go` checks behaviour through `gitexec.Run` and does not name the entry.

### [LOW] The change description omits the hooks that stop running

**Location:** _lym/landing/summary.md#Design decisions

**Issue:** The goal asks for this, but the operator merging the change needs to know two things. Global `core.hooksPath` hooks and git-lfs's pre-push no longer run on lym's pushes, and lym-pushed branches carry LFS pointers whose objects were never uploaded.

## Rejected

- include.path read despite the goal (focus 1): the goal limits the ask to "as far as git's `-c` and environment let lym override them", and git offers no way to skip an include. The included file's keys show the including file's scope and get the same overrides, so the doc.go Bound is no departure.
- The diff subcommands are incomplete (focus 2): I ran diff-tree -p, format-patch, range-diff, stash show -p, show of a blob, grep and cat-file --filters with a repository `diff.external`, `diff.<x>.command` and textconv in place, and none ran a program. The program-running keys outside the goal's list are recorded as a Bound, and the overclaim is F6.
- `-C`/`--git-dir` reading the wrong repository's config (focus 3): no production caller passes either to gitexec. lym issues no `git config --edit` or other config form that runs a program.
- configuredURL and the `--version` probe bypass the confinement (focus 4): `remote get-url` and `--version` run no hook and no config program, so only the wording is wrong, which is F6.
- Credential-helper reset and ssh precedence (focus 5): command-scope `credential.helper=` is read last and clears every helper gathered before it, URL-scoped repository ones included, and the trusted helpers come back in order. `GIT_SSH_COMMAND`, then `core.sshCommand`, then `GIT_SSH` matches git. The code-correctness fork traced both, and both are correct.
- The cost of re-reading on a detached HEAD (focus 6): the change description quotes no figure, and HEAD stamping is needed for `includeIf onbranch`.
- Tests write the operator's real state directory (focus 8): every affected package's TestMain runs `tmuxkit.Main`, whose `setTempEnv` points XDG_STATE_HOME at a temp directory and clears LYM_STATE_HOME. So `broadflows_test` going parallel writes only test state. `TestCherryPick` still asserts a failed commit step with the pick in progress.
- Stale descriptions in docs/benchmarks/test-redundancy.md, docs/research/platform/sandboxing-options-2026-10-30.md and the study body: each is a dated report of a past state.
- Two-way door: reverting the diff restores the old behaviour, and the diff changes no record format or config meaning.
