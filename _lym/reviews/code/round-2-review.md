---
verdict: APPROVED
prior:
  - id: F1
    status: resolved
    answer: "resumeConfigDir now calls launchConfigDir, which runs decideRow with rowAtLaunch and c.accountSetting over the same account file, registered accounts, home and setting that resolveLaunchAccount's settleRow uses, so for the same inputs the carry and the launch name one directory. A fixed or default prime or beam setting, a task row on a registered number, an auto row kept on a registered number and a task with no row on a fixed setting all agree. The cases a decision refuses fall back to the stored row, and the launch then refuses, so nothing launches on a mismatched directory. The two still differ only when their inputs change in between: an auto pick, which reads the usage records again, or a setting or row edited while Runner.start waits in waitWhileCovered after checkResume. A sibling switch rewriting an auto row in that window raced the same way before this change. That race is a timing window in the runner's order, not the deterministic mismatch F1 raised, and launchConfigDir's comment names the auto case. TestClaude_CarryTranscript's new prime row pins the setting-moved case and the unchanged account file."
  - id: F2
    status: resolved
    answer: "pattern/PATTERN-config-layers.md lists beam.account in the Rule line and adds the exception bullet, which says LookupAccount skips the task's own anchors so the beams above it and the prime decide."
  - id: F3
    status: resolved
    answer: "_lym/landing/summary.md's Merge danger section reads Door one-way and Blast radius hub."
  - id: F4
    status: resolved
    answer: "internal/shuttleengine/hold.go now reads that a session whose launched account is not recorded records no block, beside the held-to-one-account wait."
  - id: F5
    status: resolved
    answer: "TestClaude_CarryTranscriptReadsTheRowSetAccountWrote is gone from the tree, and TestClaude_CarryTranscript seeds its task row through engine.SetAccount(\"2\") after loginAccounts."
  - id: F6
    status: resolved
    answer: "TestCommand adds SetLetsAStrandWithNoSlugPastTheSessionRefusal over agentname.Format(\"ly\", \"\", RoleOrch), which Format accepts since it validates a slug only when one is given. TestClaude_ShowAccounts adds ASettingThatDoesNotResolveIsNamedWithItsError."
  - id: F7
    status: resolved
    answer: "TestPrepare_SettlesTheRowAtLaunch holds ThePrimeRefusesAnAutoRowOnARegisteredNumberWithNoLoginNamingItsDirectory."
  - id: F8
    status: resolved
    answer: "TestLoadConfig refuses account \"03\" naming beam.account, and TestClaude_SwitchAccount holds AnAutoRowOnDefaultIsUnusableSoItRecordsTheBlockLeavesTheRowAndReportsFalse."
  - id: F9
    status: resolved
    answer: "internal/dobbyengine/template.yaml's gate_hold_factor line keeps two spaces before its comment, and the diff no longer touches it."
  - id: F10
    status: resolved
    answer: "docs/reference/claude-accounts.md says a task worktree resolves its row when it is made, or at its first launch when it has none, and keeps it."
---

This round raises no new finding, and every prior finding is resolved.

## Focus verdicts

**resumeConfigDir and the launch's directory.**
CarryTranscript and CheckResume reach resumeConfigDir, which for a hub engine calls launchConfigDir.
launchConfigDir loads claude.yaml with LoadConfig and reads the account file with readAccountFile.
It runs decideRow with rowAtLaunch and c.accountSetting, then maps the row through accountLaunch.
Prepare and the open launch both reach resolveLaunchAccount, which calls settleRow with the same mode and setting func.
settleRow's closure calls the same decideRow on the file it decoded under the lock, then maps through the same accountLaunch.
So for unchanged inputs the two decide the same row and the same directory.
That covers a prime or beam whose `beam.account` moved, an auto row on a dropped number and a task worktree with no row.
A config that does not load, or a decision that refuses, makes the probe read the stored row; the launch then refuses itself.
An engine told no worktree reads as the default directory on both sides.
The directories can still differ when an input changes between the carry and the launch.
An auto pick reads the usage records again, and Runner.start runs checkResume before waitWhileCovered,
so an edit to the setting, a registration or the row during a pause also reaches only the launch.
The auto case is named in launchConfigDir's comment.
The same window existed before this change for a sibling switch rewriting the row.
It is no defect of this diff at BLOCKING severity, so it is recorded under F1's answer and not raised.

**settleRow's refactor.**
decideRow writes nothing.
Its callees are reads only:
c.accountSetting calls the told Worktree.Account, whose hubgeom closure reads files through PrimeWithoutGit, TaskSettingChain, ParentOf and LookupAccount.
checkLogin stats the account's directory.
pickRow reads the usage records through readCacheRecord, whose state.ReadJSON takes a read lock and tolerates a missing lock file.
The closure stores the same row as before the refactor.
In the rowKeep case decideRow returns the held row and the new equality check returns the file unchanged, as the old early return did.
In the other cases the old closure always assigned the settled row.
The new one skips the assignment only when the held row already equals it, which leaves the same map.
An unusable held row can never equal the settled row, since every row decideRow returns is usable.

## Notes below the incremental bar

- The change description's line that only a launch, the creation pick and `lym claude account set` run a pick no longer holds strictly.
  The same wording is in claudeengine's doc.go.
  The resume probe now computes a pick through decideRow and pickRow without storing it,
  which is also wider than D7's sentence that a resume probe only reads the row.
  The probe still writes nothing, and computing the pick is what keeps the carry in step with D6's and D10's launch.
  It is no BLOCKING defect, so this incremental round raises no finding for it.
