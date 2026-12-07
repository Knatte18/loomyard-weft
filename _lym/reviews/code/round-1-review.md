---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: decision
    origin: lens:code-affected-set
    location: pattern/PATTERN-cwd-resolution.md:9
    summary: The diff loosens the PATTERN-cwd-resolution background to admit a file-writing verb as a ResolveWithin caller, with no PATTERN change, added entry or ruling in the record approving it.
    fix: "Leave the code and the background text in place and defer this finding to the run's parent, who chooses one of two ways. (a) Accept the loosened rule, so the background's new text stands as written: `ResolveWithin` may be called by a verb that only reads, or that rewrites only files its caller names inside the worktree. (b) Keep the base rule. Then revert the background, the `ResolveWithin` doc comment and the two docs to \"read-only verb\", and solve the board entry the other way it offers: state in the prompt which directory each verb runs from. The fixer makes neither change on its own."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/loomcli/armwithin_integration_test.go:83
    summary: No test pins arm keeping the caller's directory as c.cwd for fmt (arm.go:226-228), so reverting it leaves every test green while a relative path typed below the anchor would format a same-named file at the anchor.
    fix: "In `TestArm_WorktreeFileVerbsFromTheRecordsSibling`, add a step that arms `fmt` from a subdirectory of the code checkout, `filepath.Join(root, \"sub\")`, and passes the relative path `a.go`. Before arming, write `misformattedGo` to both `root/sub/a.go` and a separate `root/a.go`. Assert that `root/sub/a.go` now holds `formattedGo` and that `root/a.go` still holds `misformattedGo`. The fixture's anchor is `.` (`pairHubShape`), so `root` is the anchor. Without the assignment at `arm.go:226-228`, `c.cwd` would be the anchor, `root/a.go` would be formatted instead, and the step fails. The existing step writes its own `a.go` at the root, so give the new root file another name, such as `b.go`, in both places, or run the new step first. The execute helper arms from `sibling`, so give it a cwd parameter."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/loomcli/cli.go:299
    summary: "The pre-run still reconciles the hub only when the strict lymcwd.Resolve accepts the cwd. For fmt and lint-comments run from below the anchor or a records-sibling subdirectory it skips the reconcile, and lint-comments then loads gate.yaml unreconciled. The comment at cli.go:298 is now false for these verbs."
    fix: "In `resolvePersistentPreRun` (`internal/loomcli/cli.go:296-302`), pick the resolver the way `arm` does: `resolve := lymcwd.Resolve; if verbActsOnWorktreeFiles(cmd.Name()) { resolve = lymcwd.ResolveWithin }`, then call `resolve(cwd)` in place of `lymcwd.Resolve(cwd)`. Reword the comment at line 298 so it says a cwd its verb's resolver refuses is left to that verb's own resolve. `verbActsOnWorktreeFiles` is in the same package, `loomcli`."
  - id: F4
    severity: LOW
    class: design
    origin: handler
    location: internal/loomcli/lintcomments.go:67
    summary: "The lint-comments findings answer lists file:line paths relative to the code checkout but does not name the checkout, so a session in the records sibling cannot tell which tree the paths are relative to. The clean answer names it in its worktree field."
    fix: "In `lintCommentsCmd`'s findings branch (`internal/loomcli/lintcomments.go:67-69`), add `\"worktree\": c.env.WorktreeRoot` to the `ErrFields` map beside `\"findings\"`. Extend the help sentence at line 44 to say both a clean answer and a findings answer name the worktree."
  - id: F5
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/loomcli/cli.go:314
    summary: "The comment on arm's error still says it comes from lymcwd.Resolve, but for fmt and lint-comments it now comes from ResolveWithin and can be ErrCwdOutsideAnchor. The matching comment in arm.go:217-218 was updated; this one was not."
    fix: "Reword `internal/loomcli/cli.go:314-315` to say that the error `arm` returns from its cwd resolve is already self-describing, so it is reported as it is and its text is not printed twice. Name no single resolver."
---

### [MEDIUM] The PATTERN-cwd-resolution background is loosened with no record approving it

**Location:** `pattern/PATTERN-cwd-resolution.md:9`

**Issue:** At the review base, the background let only a read-only verb call `ResolveWithin`.
The diff rewrites that rule to admit `fmt`, which writes files, in the same change that needs the admission.
It also rewords `lymcwd.ResolveWithin`'s doc comment, `docs/overview.md` and `docs/shared-libs/lymcwd.md` to match.
The decision record has no `## PATTERN changes` section, no `Added after Discussion` entry and no ruling, and no commit carries a `Pattern-Departure:` trailer.
The board entry offered a route that needs no rule change: state in the prompt which directory each verb runs from.
The loosening is narrow: `fmt` still refuses any path outside the worktree root, and it writes only the files it is named.
Whether to loosen a repository constraint is the parent's call, not the fixer's.

### [MEDIUM] No test pins the caller's directory as the base for relative fmt paths

**Location:** `internal/loomcli/armwithin_integration_test.go:83`

**Issue:** `arm` sets `c.cwd = cwd` for `fmt` and `lint-comments` (`arm.go:226-228`), overriding the anchor path that `wireLightweight` sets (`wiring.go:389`).
The change description lists this as a change.
`TestFmtCmd` hand-populates `cwd` and never reaches `arm`.
The new test arms only from the sibling root and passes an absolute path.
A regression would let `fmt`, run below the anchor with a relative path, rewrite a same-named file the caller never named.

### [LOW] The pre-run's reconcile still uses the strict cwd gate

**Location:** `internal/loomcli/cli.go:299`

**Issue:** `resolvePersistentPreRun` calls `hubgeom.ReconcileBeforeLoad` only when `lymcwd.Resolve(cwd)` succeeds.
`arm` now accepts any cwd below the anchor or in the records sibling for these two verbs, but the strict gate refuses those cwds.
So no reconcile runs before `lint-comments` loads `gate.yaml` through `commentLintExtensionsSource`.
The comment at line 298, "left to the verb's own resolve, which refuses it", no longer holds for these verbs.
From the records-sibling root the strict call resolves the sibling as its own worktree, and the reconcile runs over the same hub, so that case is harmless.
The fork rated this MEDIUM.
It stays LOW because `EnsureOrWarn` is best effort and the next invocation from the anchor reconciles.

### [LOW] The lint-comments findings answer does not name the worktree its paths belong to

**Location:** `internal/loomcli/lintcomments.go:67`

**Issue:** The board entry asks that these verbs stop teaching an agent their directory through refusals.
From the records sibling, a findings answer lists paths such as `internal/x/y.go:12: ...`, which are relative to the code checkout, with nothing naming that checkout.
The clean answer and the lint-error answer both name `c.env.WorktreeRoot`.
The findings answer is the one outcome that leaves the agent to guess the base directory.

### [NIT] The pre-run comment still names lymcwd.Resolve as the error's source

**Location:** `internal/loomcli/cli.go:314`

**Issue:** For `fmt` and `lint-comments`, the error now comes from `ResolveWithin` and may be `ErrCwdOutsideAnchor`.
The diff reworded the matching comment in `arm`, but not this one.

## Rejected

- code-correctness finding 1 (BLOCKING, `ResolveWithin` skips the closed-area hub guard): no hole opens.
  `checkAreaHub` (`cmd/lym/main.go:181-193`) runs `areacli.RootCheck` on the cwd ahead of every step that resolves it.
  It refuses a non-exempt invocation whose cwd lies on or under an area hub the process is outside, and `fmt` and `lint-comments` are not in the exempt list (`internal/areacli/guard.go:56`).
  `ResolveWithin` reaches only the worktree that owns that same cwd, in the same hub.
  `fmt` writes only paths strictly inside that worktree, so nothing beyond the already-checked hub is touched.

Focus verdicts that raised no finding:

- Pre-run from the records sibling and from below a subpath anchor.
  Run-id resolution skips `fmt`'s paths, the seed and recipe reads go to the owner's location, and the wiring and config dirs come from the owner's location.
  Only the reconcile in F3 still runs through the strict gate.
- `c.cwd` is set only on a successful arm, and only for the two verbs.
  Every other verb keeps the anchor path from the wiring.
- `fmt` under `ResolveWithin` rewrites only paths whose symlink-resolved form lies strictly inside the code worktree.
  A path that resolves into the records sibling, or through its links to anywhere else, is refused as outside, so the background's new wording holds.
- A relative code path typed from the records sibling resolves against the sibling and is refused.
  The documentation says relative paths resolve against the current directory, and the refusal now names the worktree to use, so this is no defect.
- The new test fails against the old resolver, as the change description claims.
  Under the old resolver, `fmt` refuses the absolute code path and `lint-comments` reports the sibling as its worktree.
- The help text, `doc.go`, `docs/overview.md`, `docs/shared-libs/lymcwd.md` and the change description match the code.
  The merge danger call holds: `two-way`, blast radius `loomcli`.
  The diff changes no record format, no config meaning and no outward push.
  The `Root-Cause:` trailer names the defect the diff removes.
