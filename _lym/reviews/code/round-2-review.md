---
verdict: APPROVED
findings:
  - id: F1
    carries: F4
    severity: MEDIUM
    class: consistency
    location: internal/gitexec/doc.go:71
    summary: "The parent's and the arbiter's ruling on round-1 F4 chose option (a) and asked for the closed-area gap to be stated in internal/gitexec/doc.go, next to the hooks-directory paragraph, and in the background of pattern/PATTERN-gitrepo-client-boundary.md. Neither file says it: grep finds no mention of an area in either, and the area geometry (internal/areacli/geometry.go) grants no path under the per-user state directory but the hub records and the Claude accounts directory, so lym's post-checkout hook neither installs nor runs inside a closed area."
    fix: "In internal/gitexec/doc.go, under `# Repository config`, after the line `// It holds lym's post-checkout hook alone.` (line 71), add `// Bound: a closed area grants no access to lym's hooks directory, so inside an area lym's post-checkout hook is neither installed nor run; the install logs a warning and the add or clone goes on.` In pattern/PATTERN-gitrepo-client-boundary.md, section `## Repository programs`, at the end of the first bullet (after `A hook in a repository's own hooks directory, or one its core.hooksPath names, never runs under lym's git.`), add the line `  A closed area grants no access to lym's hooks directory, so lym's post-checkout hook is neither installed nor run inside an area.` Add no area grant, per the ruling; leave runHookInstall's non-fatal warning as it is."
prior:
  - id: F1
    status: resolved
    answer: "programKey now guards with `at < 0`, so `filter..clean` and `merge..driver` reach their cases; the AnEmptyNamedFilterOrMergeDriverIsOverridden row of TestRepositoryOverrides pins both. A dotted subsection such as filter.a.b.clean also reaches the filter case, since the variable is taken after the last dot."
  - id: F2
    status: resolved
    answer: "neutralFilterValues no longer holds required. Run against real git in a scratch repository: with a local required filter and `-c filter.evil.clean=` (and separately `-c filter.evil.process=`), `git add` dies with `clean filter 'evil' failed`, exit 128, and the filter's program never ran. The doc.go and summary wording matches."
  - id: F3
    status: resolved
    answer: "overridesFor resolves the top with dotgit.FindRoot and passes it to configFiles. Run from a subdirectory, real git prints `file:.git/config` and `file:.git/evil.inc`, both relative to the worktree top, which is what configFiles now joins them to."
  - id: F4
    status: open
    answer: "Ruled in scope with option (a); the doc.go and PATTERN background statements the ruling asked for are not in the diff. Carried as F1."
  - id: F5
    status: resolved
    answer: "SANDBOX-FABRIC-SUITE.md F16 now checks the hook under `<per-user lym state dir>/git-hooks`, the warning on a diverged `lym fabric checkout`, and that hooks in `.git/hooks` and under a repository core.hooksPath stay in place and write no marker; the post-checkout.user variations are gone."
  - id: F6
    status: resolved
    answer: "PATTERN.md's entry, the background's lead and Rule line, the README outcome and the study outcome now name the overridden key set; doc.go and runCoreWithin's doc name the four unconfined spawns, which match the raw exec.Command sites in internal/gitexec (gitexec.go --version, repoconfig.go listing, hostgate.go remote get-url)."
  - id: F7
    status: resolved
    answer: "repositoryOverrides refuses a repository filter process over a trusted clean or smudge with an error naming the way forward; the ARepositoryProcessOverTheOperatorsCleanIsRefused row pins it."
  - id: F8
    status: resolved
    answer: "configEntry carries hasValue from parseConfigList and add emits `-c key` for a valueless entry. Real git prints a valueless key in -z mode with no newline, as parsed, and `git -c foo.bar config --type=bool foo.bar` answers true. The AValuelessOperatorEntryIsPassedOnWithNoValue row pins it."
  - id: F9
    status: resolved
    answer: "InstallPostCheckoutHook writes through writeFileAtomically, now taking a mode, a same-directory CreateTemp, Chmod 0o755 and Rename; the uncontainedwrite allowlist entry names it. The fixed-differently route reuses the existing helper and meets the finding."
  - id: F10
    status: resolved
    answer: "The Rule line no longer claims only gitexec builds the overrides, and TestRun_StartsNoProgramTheRepositoryNames names PATTERN-gitrepo-client-boundary in its doc comment."
  - id: F11
    status: resolved
    answer: "summary.md's Design decisions now says lym's git runs no hook but its own post-checkout, naming the repository hooks, a global core.hooksPath and git-lfs's pre-push, and that a lym push uploads no LFS objects."
---

### [MEDIUM] The closed-area gap the F4 ruling accepted is stated nowhere

**Location:** `internal/gitexec/doc.go:71`, and the first bullet of `## Repository programs` in `pattern/PATTERN-gitrepo-client-boundary.md`.

**Issue:** Both rulings on round-1 F4 accept that lym's post-checkout drift warning neither installs nor runs inside a closed area, on condition that the fixer states it in `internal/gitexec/doc.go` beside the hooks-directory paragraph and in the PATTERN background.
The diff adds neither statement.
The gap holds as described: `internal/areacli/geometry.go` derives no grant for `lymdirs.GitHooksDirName` under the user state directory, so `gitexec.HooksDir()` points at a path an area cannot reach.
F4 was ruled in scope, so it is carried as fixer work with class `consistency`.

## Notes on the focus questions

- `programKey` with an empty or dotted subsection: `filter..clean`, `merge..driver` and `filter.a.b.clean` all reach their override case; the empty form has its own row in `TestRepositoryOverrides`.
  A key with no subsection, such as `filter.clean`, names no driver git looks up, so leaving it alone is correct.
- A required repository filter: run against real git, `add` fails loudly with exit 128 and stores nothing, whether the clean or the process is emptied.
  A repository `filter.<x>.process` over a trusted clean or smudge is refused before git starts, so the trusted clean is never silently skipped.
- Relative origins from a subdirectory: git prints them against the worktree top, and `configFiles` now joins them there.
- A valueless trusted key: passed back as `-c key`, which git reads as true.
- The shared hook: replaced by a same-directory rename at mode 0755.
  Inside a closed area it is unreachable, which is the carried finding.
  The test suite keeps the hook out of the operator's state directory: `tmuxkit.Main` points `XDG_STATE_HOME` at a temporary directory and unsets `LYM_STATE_HOME`.
- Wording: the PATTERN entry and background, the README and study outcomes, `doc.go`, the `runCoreWithin` doc, F16 and `summary.md` describe the overridden key set, the four unconfined spawns, and which hooks stop running under lym's git, as the code does.
  The `(test)` tag on the Repository programs rule is enforced by `TestRun_StartsNoProgramTheRepositoryNames`, which names the entry, together with the tier0 rows for the keys that real git cannot easily show running.
