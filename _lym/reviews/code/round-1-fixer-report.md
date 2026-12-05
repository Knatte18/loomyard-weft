---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "The proposed tier3 test with a desktop session was not made; a tier1 test drives openHostWindow with a stand-in Konsole and a stand-in lym that record their arguments, since no kit for a tier3 desktop session was found and the argv contract needs none. The hub desktop script is not exercised: openHostWindow reads no hub config, so the test pins the arguments alone, and the name a;b=c reaches Konsole only as the value after --worktree, while the title abc is the only text in the tabtitle setting."
  - id: F5
    disposition: fixed-differently
    reason: "The lym ide refusal is exercised from a pane (lym ide menu answers a refusal naming VS Code and the repositories the area writes). The hibernate half is not: lym hibernate request only records the request, and the Hibernate function that reaches HibernateFromInside runs in the prime's dobby (internal/hibernatecli/deps.go:148, spawn.go:18), so no pane command reaches systemctl without a running dobby. The probe's HibernateFromInside call stays. Closing it needs a decision from the parent: accept the probe as the test of that path, or build a rig that runs the prime's dobby inside the area."
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed-differently
    reason: "The proposal reads cat-file's exit 1 as not held, but git cat-file -e on a missing full commit id exits 128 (checked in a throwaway repository), so that rule would report every missing commit as a broken clone. holdsCommit now runs rev-parse --verify --quiet, which exits 1 for a missing commit and 128 for a broken clone, reads only exit 1 as not held, and wraps any other error with the way forward that gitIn uses; commitOnDeployBranch wraps a merge-base error other than exit 1 the same way."
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
---

# Fixer-report, code round 1

## What changed

Commits, oldest first:

- `areacli: fix F1, F2, F4, F5, F6, F7, F8, F9`, one commit because the findings chain through `hostexits.go`, `deploygit.go`, `area_test.go`, `export_test.go` and `reedcli/areaattach.go`.
- `docs: fix F3`.
- `areaengine: fix F10`.
- `areacli: fix F2`, after the self-check: the package doc names the path-list rule, and a table row covers the hub root itself.

Per finding:

- F1: `hostexits.go` exports `HostAttachCommand`, `HostAttachVerb`, `HostAttachHubFlag`, `HostAttachHubKeyFlag` and `HostAttachWorktreeFlag`.
  `openHostWindow` builds the attach argv from them.
  `reedcli/areaattach.go` defines `hubFlag`, `hubKeyFlag` and `worktreeFlag` from them, and `attach.go` and the three `cmd.Name()` checks in `cli.go` use `areacli.HostAttachVerb` (the review named two checks; the file holds three, and all three changed).
- F2: `environmentWithoutHubPaths` splits each value on the path-list separator, drops every absolute element under the hub root, drops the variable when none is left, and keeps an unchanged entry as it was.
  `TestEnvironmentWithoutHubPaths` pins it in rows; `hostDeploy` and the deploy subtest in `TestArea` carry a list variable as the review asked.
- F3: the area entry of `docs/overview.md` lists `deploy` and `place-window`, the served verbs `window`, `hibernate` and `deploy`, and the Land row's pending deploy and notice.
- F4: `hostexits_test.go` (`TestHostWindow`) and `export_test.go`, as the reason above says.
  The second subtest pins the F8 behaviour.
- F5: `TestArea`'s `HostExitsTakeNoCommandFromTheArea` runs `lym ide menu` from a pane.
- F6: the deploy command of the confirmed run in `TestArea` writes a newer pending commit into the record, and the assertions read `Deployed` equal to the deployed commit and `Pending` equal to the newer one, then `--drop` clears it.
- F7, F8, F9, F10: as the dispositions say.
  F8 logs the placement child's failure with `logger.Warn`, naming the worktree and Konsole's pid, and returns nil.
  F9 deleted the unreachable check.

## Red-checks

- `TestHostWindow`: the placement-failure path made to return an error; both subtests failed, then the edit was restored.
- `TestEnvironmentWithoutHubPaths`: the list split replaced by the whole value failed the three list rows; the hub-element test of `isWithin` shifted to a subdirectory failed six rows, including the new hub-root row; both edits were restored and `git diff` showed only the intended changes.
- The F2, F5 and F6 changes in `TestArea` are not red-checked: `TestArea` skips on this host (Landlock ABI 3, it needs ABI 9), so the tier2 gate ran it as skipped.
  Their assertions were read against the code by the self-check's correctness lens.

## Self-check

- fix-code-correctness: returned a report, no findings.
- fix-affected-set: returned a report, no findings.
- fix-consistency: LOW, `internal/areacli/doc.go` still described the old whole-value rule. Fixed.
- fix-proposal: MEDIUM, the path-list split also rewrites a variable that is no path list. Disputed, ground `premise false`: only an element that is an absolute path under the hub root is removed, which is the area's own path the deploy must not carry, and every other element and entry stays as it was (`internal/areacli/deploygit.go:188`). The same finding noted that no row covered the hub root itself: `isWithin` accepts it (`internal/areacli/hub.go:103`), and a row was added.
- fix-proposal: LOW, F9's claim about the supervisor's check. Verified, no change: `CheckWorktreeName` refuses a name with `/` (`internal/areaengine/hostexits.go:88`).
- fix-proposal: LOW, the `up` verb and the help text of `attach` still name their words literally. Disputed, ground `premise false`: neither names the host form's constants, and `up` is no part of that form (`internal/reedcli/cli.go:218`).
- fix-proposal: LOW, other docs may keep the old deploy sentence. Checked: `internal/areacli/doc.go` was the one, and the consistency finding above covers it.

## Disputed

- fix-proposal's MEDIUM on F2's path-list split and its LOW on the literal `up` verb, both ground `premise false`, with the evidence in the self-check lines above.
  They are fork findings, not review findings, so they carry no entry in the frontmatter.

## Deferred

None.
The hibernate half of F5 is recorded under F5's reason: the parent decides whether the probe stands as its test or a rig runs the prime's dobby inside the area.

## Rulings

None reached this round.
