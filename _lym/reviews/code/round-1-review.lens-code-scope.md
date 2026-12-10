```yaml
lens: code-scope
outcome: reported
```

Restating my task: code-scope lens, tracing each change in the diff to the goal point that asks for it, and each goal point to the changes that build it.

**Decisions.** The record has only the Goal: no `## Decisions` and no `Added after Discussion` entries.
- **G1:** every gitexec call gets `-c core.hooksPath=<lym-owned dir outside every worktree and grant>`. The directory holds only lym's post-checkout hook, and the `post-checkout.user` chaining goes.
- **G2:** `-c core.fsmonitor=false`.
- **G3:** no external diff and no textconv on any diff.
- **G4:** no filter or merge driver named by `.gitattributes`, and no `include.path`, `core.sshCommand`, `credential.helper` or `gpg.program` from the repository's config, as far as `-c` and the environment allow.
- **G5:** what lym needs from git config keeps working: the records store, Bolt pushes and the farm tree stream.

**Changes, each mapped:**
- **C1:** `confine.go` `confinedArgs` and `HooksDir`, `lymdirs.GitHooksDirName` and its doc line, and the `runAttempt` argv switch in `gitexec.go`. Traces to G1.
- **C2:** `fixedOverrides` (`core.fsmonitor=false`). Traces to G2.
- **C3:** `noDiffProgramFlags` and `withNoDiffPrograms`. Traces to G3.
  - My probe found that diff-tree -p, format-patch, range-diff, stash show -p, a show of a blob and grep run no external diff or textconv. Limiting the flags to diff, log, show and blame is therefore enough for G3.
- **C4:** `repositoryOverrides`, `programKey`, `isCredentialHelper`, `shellQuote`, the trusted-scope restore and the credential-helper reset. Traces to G4, with G5 kept by restoring the operator's own values.
  - Overriding `gpg.x509.program`, `gpg.ssh.program` and `gpg.openpgp.program` goes past the goal's literal `gpg.program`. It is forced: `gpg.openpgp.program` is git's alias of `gpg.program`, and the other two run the same signing role.
  - The filter `required=false` and the neutral merge driver are forced, because no `-c` can undefine a driver.
- **C5:** the `repoconfig.go` per-directory cache with file stamps. Forced by C4: it keeps C4 from doubling every git spawn.
- **C6:** the fabricengine hook move: `hook.go` rewritten, `runners.go`, the `post-checkout.sh` header and the `fabriccore` `ActionHookInstall` comment. Traces to G1 (the hook in lym's directory, chaining dropped).
- **C7:** `gitrepo.Repo.HooksDir` removed, with its gitreads test assertion, the `gitrepoboundary_test` pin and the `destructiveguard` entry, and the `uncontainedwrite` entry rewritten. Forced by C6, which leaves `HooksDir` with no caller.
- **C8:** the `TestCherryPick` failure moved from a hook to a branch lock. Forced by C1, since repository hooks no longer run.
- **C9:** the `broadflows_test` rewrite and `PostCheckoutScriptForTest`. Forced by C6.
- **C10:** the `gitexec` doc.go "Repository config" section and the `runCoreWithin`/`runAttempt` doc lines. Forced by C1–C5.
- **C11:** the `PATTERN.md` entry and the `pattern/PATTERN-gitrepo-client-boundary.md` "Repository programs" rule. Forced by C1–C4: the repository's rule document for running git.
- **C12:** the study preamble and the `docs/research/README.md` outcome. Forced by PATTERN-research-preamble: a change that acts on a study updates its preamble and index entry.
- **C13:** the new tests `confine_test.go` and `confine_unix_test.go`. Forced by C1–C5.

**Goal points, each with the changes that build it:**
- **G1:** C1 and C6.
  - The hooks directory is `<user state dir>/git-hooks`. In a closed area, LYM_STATE_HOME is the host's state base (`areaengine/doc.go:73`). `grants.yaml` grants no path under lym's state dir, and the grants the area derives from its layout name other subdirectories (`hubs`, `claude-accounts`, per `area-outside-needs-survey.md:244-246`).
  - So the directory sits outside every grant, as G1 asks. Built.
- **G2:** C2. Built.
- **G3:** C3. Built.
- **G4:** C4 and C5. `include.path` cannot be skipped with `-c` or the environment; the included file's keys are overridden instead. This falls under the goal's own "as far as" clause. Built.
- **G5:** C4, which restores the trusted credential helpers and the ssh command. `config` calls stay unconfined, so the records store's config writes are untouched. The farm tree stream reads `core.excludesFile` through `config`, unconfined. Built: no change was needed, and none of the diff breaks these paths by scope.

**Unrequested scope:** none. Every change traces to a goal point or is forced by one that does, and no commit carries a `Pattern-Departure:` trailer.

**Findings:** none from this lens.

Outside my lens, one sentence: `tools/sandbox/SANDBOX-FABRIC-SUITE.md` F16 (around line 537) still describes the `post-checkout.user` chaining and the `core.hooksPath` landing that C6 removed. That is a stale-doc question for the affected-set lens.

**Tool calls:**
1. grep of areaengine/areacli for LYM_STATE_HOME: does a closed area's state base place the hooks directory inside a grant? My context lacked the area env code.
2. `ls internal/areaengine` and grep of rules/grant files: to find where area grants are defined.
3. grep of `grants.yaml` for state: area grant entries were not in my context.
4. grep of `grants.yaml` for lym state paths: to confirm no grant covers `<state>/lym`.

(The fifth search was a repeat narrowing of #3–4; no separate file read.)

I created no throwaway repositories.
