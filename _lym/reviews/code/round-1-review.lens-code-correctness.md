```yaml
lens: code-correctness
outcome: reported
```

**Lens: code-correctness.** I traced every function and branch the diff adds or changes, with one concrete case each:

- `confinedArgs`, `config` subcommand: args returned unchanged. Correct.
- `confinedArgs`, other subcommand: hooksPath, then the fixed overrides, then the repository overrides, then the args. A caller's own `-c` comes later and wins. Correct.
- `confinedArgs`, error paths: `HooksDir` failing (no HOME or XDG) and `overridesFor` failing are both propagated, and `runAttempt` returns -1 with the err. Correct.
- `withNoDiffPrograms`: `-c a.b=c diff --quiet` inserts after `diff`. `--version` has no subcommand and is left alone, `show-ref` does not match `show`, and `--` after the subcommand stays after the flags. Correct.
- `parseConfigList`: an empty string gives no entries, and a valueless key gives value "". The parse is correct, but the valueless value flows into finding 4.
- `repositoryOverrides`, credential branch: a repository URL-scoped helper triggers `credential.helper=`, then the trusted helpers come back in order. The command scope is read last, so the clear also drops the URL-scoped repository helper. Correct.
- `repositoryOverrides`, ssh: `GIT_SSH_COMMAND` set gives no override; `GIT_SSH` gives the quoted program; neither gives `ssh`. Correct.
- `repositoryOverrides`, gpg aliases: global `gpg.program` with local `gpg.openpgp.program` gives the trusted value on `gpg.openpgp.program`. Correct.
- `repositoryOverrides`, `=` in a key: refused. Correct.
- `programKey`, `filter..clean` (empty subsection): `at == 0` means it is not overridden. **Wrong** (finding 1).
- `programKey`, `merge..driver`: same branch. **Wrong** (finding 1).
- `programKey`, `filter.x.process` set by the repository while a trusted scope sets `clean` and `required`: the override `process=` disables the trusted clean, so git dies. **Wrong** (finding 3).
- `programKey`, neutral `required=false` on a repository-required filter (git-crypt, `git lfs install --local`): lym's git silently commits unfiltered content. **Questionable** (finding 2).
- `overridesFor`, first call: candidates are stamped before the read, read-named files are stamped stale, the second call re-reads, the third call hits. Correct.
- `overridesFor`, `listConfig` failure: the error is returned and the store is left untouched. Correct.
- `overridesFor`, `cwd` a subdirectory: the include target resolves to the wrong path. **Wrong** (finding 5).
- `configFiles` and `includeTarget`: an absolute value, a `~/` value and a relative value at top level are all correct. A relative origin under a subdirectory `cwd` is **wrong** (finding 5).
- `candidateConfigFiles`, outside a repository: returns nil. Correct.
- `fileStamp.current`: absent then absent is current, absent then present is not, and a stale stamp is never current. Correct within the documented tick bound.
- `listConfig`: a non-zero exit gives a `*GitError` carrying `configListArgs`, and a missing `cwd` gives the exec error. Correct.
- `InstallPostCheckoutHook`, same content but not executable: falls through to the Chmod. Correct.
- `InstallPostCheckoutHook`, read error other than not-exist (the hook path is a directory): the WriteFile error is returned. Correct.
- `InstallPostCheckoutHook`, concurrent install: the write is not atomic into a shared directory (finding 6).
- `runHookInstall`: an install failure is logged and swallowed, as before. Correct.

## Findings

1. **BLOCKING · design · internal/gitexec/confine.go `programKey` (`if at <= 0`).** A filter or merge driver with an empty subsection name (`[filter ""]` or `[merge ""]` in the repository config) is never overridden, and `.gitattributes` `filter=` or `merge=` reaches it.
   - Evidence: in `.scratch/gitcheck-code-correctness`, `git config --list` printed `filter..clean`, and with `*.e filter=` and `*.t merge=` in `.gitattributes`, `git add`/`commit` ran the clean program and `git merge` ran the driver (markers `emptyclean` and `emptymerge` left).
   - Why it is missed: for `filter..clean` the code computes `rest = ".clean"` and `LastIndex = 0`, so it returns not-ok.
   - Fix: accept `at == 0` (an empty subsection), rejecting only `at < 0`.

2. **MEDIUM · design · internal/gitexec/confine.go `neutralFilterValues` (`"required": "false"`).** A filter the repository marks required becomes a silent pass-through.
   - What breaks: a repository whose local config defines a required filter (git-crypt writes `filter.git-crypt.{clean,smudge,required}` locally, and so does `git lfs install --local`) then has lym's commits store plaintext or raw blobs, and pushes them, instead of failing.
   - Evidence: confine.go `neutralFilterValues`, and the `RepositoryFiltersRunNothing…` row in confine_test.go, which asserts `filter.evil.required=false`.
   - Fix: keep `required=true` where the repository set it, so the call fails loudly rather than storing unfiltered content.

3. **LOW · design · internal/gitexec/confine.go `repositoryOverrides`/`programKey` (per-variable override of `filter.<x>.process`).** When the repository sets only `filter.x.process` and a trusted scope sets `filter.x.clean` and `required=true`, the override `filter.x.process=` makes git skip the trusted clean, because a non-NULL process disables clean and smudge. Every `git add` of such a path then dies.
   - Evidence: `git -c filter.lfsish.clean=cat -c filter.lfsish.required=true -c filter.lfsish.process= add c.p` gave `fatal: c.p: clean filter 'lfsish' failed`, exit 128.

4. **LOW · design · internal/gitexec/confine.go `repositoryOverrides` (`add(key, value)` for the trusted value and the trusted helpers).** A trusted entry written valueless (implicit true, such as a bare `required` under `[filter "lfs"]` in the global config) is parsed with value "" by `parseConfigList`. It is then re-emitted as `-c key=`, and git reads an empty string as false.
   - Evidence: repoconfig.go `parseConfigList` (`strings.Cut` with no newline gives ""), and confine.go `add`.

5. **MEDIUM · design · internal/gitexec/repoconfig.go `configFiles` (`origin = filepath.Join(cwd, origin)`).** git prints a relative origin against the worktree top, not against `cwd`. For a call whose `cwd` is a subdirectory, the include target is resolved and stamped at the wrong path.
   - Evidence: `git config --list --show-origin` run in `sub/` printed `file:.git/config include.path=evil.inc`, a path relative to the worktree top.
   - Consequence: an included file created or edited after the first read, with `.git/config` untouched (the very case `TestRun_StartsNoProgramTheRepositoryNames` drives at the top level), is never noticed. Its program-running keys then go un-overridden for that `cwd`.
   - Fix: resolve a relative origin against the worktree root (`dotgit.FindRoot`) or the git dir.

6. **LOW · design · internal/fabricengine/hook.go `InstallPostCheckoutHook` (`os.WriteFile(hookPath, …)`).** The hook is now one shared file that every git lym starts, in every repository and hub, executes. It is rewritten in place (truncate, then write), not by a same-directory temp file and rename. A concurrent checkout can therefore run a truncated or partial script while one lym process installs or upgrades it.
   - Evidence: hook.go install body, and confine.go `HooksDir` (one directory for every git child).

Throwaway repository I created: `/home/knatte/Code/loomyard-LYMHUB/gitexec-hardening/.scratch/gitcheck-code-correctness`, removed with `rm -r`.

## Tool calls

1. Read `post-checkout.sh` and grepped the `RunWithEnv`/`runCheckedEnv` callers. The context lacked the hook body and the env-passing callers that the config read must match.
2. Read `treepack.go` CheckOutTree and the `merge.go` env, then probed in the throwaway repository: origins listed from a subdirectory, and the empty-subsection filter. Git's behaviour was not in context.
3. Probed the empty-name merge driver, the neutral merge driver, and the process override with a trusted clean and required. Git's behaviour was not in context.
4. Removed the throwaway repository with `rm -r` on its literal path, as the fork rules require.
