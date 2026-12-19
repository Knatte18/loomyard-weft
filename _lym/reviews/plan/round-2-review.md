---
verdict: BLOCKING
findings:
  - id: F11
    severity: BLOCKING
    class: design
    location: _lym/plan/10-reedengine-server-flow.md#Intent
    summary: "Card 10 makes TestShowToggleOutcome a parallel subtest of TestServer_RealTmux, though it swaps the package-level tmuxVersionProbe and floor cache that other engines' boots read; D5 puts such a subtest in the family's serial test."
    fix: "In card 10's Intent, send TestShowToggleOutcome to TestServerSerial_RealTmux. (1) Change the sentence before the destination list to except the three tests named for the serial companion. (2) Mark the slacktoggle_test.go bullet as going to the serial companion. (3) Drop TestShowToggleOutcome from the list of parallel subtests (keep the Slack toggle's boot test there) and replace 'it runs at tier2 inside family 4' with: it runs at tier2 as a subtest of TestServerSerial_RealTmux. (4) Say that it sets the process-global version probe through setTmuxVersionProbeForTest (tmuxfloor_helper_test.go:10-23), and that the serial companion's doc comment names that state. Unverified: that the moved rows still fail once ShowToggleOutcome is broken."
  - id: F1
    carries: F1
    severity: MEDIUM
    class: design
    location: _lym/plan/11-reedengine-redundancy-cut.md#Intent
    summary: "Card 11 now folds or deletes the fake-driven tier0 tests, but reedengine's tier0 tests that drive no fake and are no table of a pure function (config and state tests among them) still stay, so the acceptance criterion on tier0 test functions cannot hold."
    fix: "Two choices. Choice one: the criterion admits these tests, which takes a decision-record entry from the run's parent (the fixer report leaves the point under its open-for-the-parent heading, and the record holds no entry on it); card 11 step 3 then names them among what it keeps. Choice two: card 11 step 4 also covers every tier0 test that drives no fake and is none of the admitted kinds, moving each as a subtest that keeps its assertions into a card 1 family test (family 4 when no family's verbs call it), with a test carrying //testtiming:keep still asserting what its marker names. Unverified: that a moved subtest still fails once the code it covers is broken."
prior:
  - id: F1
    status: open
  - id: F2
    status: resolved
  - id: F3
    status: resolved
  - id: F4
    status: resolved
  - id: F5
    status: resolved
  - id: F6
    status: resolved
  - id: F7
    status: resolved
  - id: F8
    status: resolved
  - id: F9
    status: resolved
  - id: F10
    status: resolved
    answer: "Settled by the added entry titled: Added after Discussion (parent, 2026-12-19): Reedengine's rig may span three files for the Linux-only pty harness"
---

### [BLOCKING] A test that swaps a package variable runs as a parallel subtest

**Location:** `_lym/plan/10-reedengine-server-flow.md`, Intent, the destination list the round 1 fix added.

**Issue:** The list sends every top-level test to a subtest of `TestServer_RealTmux`, whose subtests are parallel,
except the two named for the serial companion.
`TestShowToggleOutcome` is not one of the two.
It calls `setTmuxVersionProbeForTest` (`slacktoggle_test.go:55`), which assigns the package variable `tmuxVersionProbe`
and resets the process's floor cache, and restores both at cleanup (`tmuxfloor_helper_test.go:10-23`).
Its own doc comment says it does not run in parallel for that reason.
`CheckTmuxFloor` and `lacksAllowSetTitle` read the variable (`tmuxfloor.go:105`, `:138`),
and every boot checks the floor (`lifecycle.go:391`).
The parallel family tests would therefore race on the variable and could read the fake `tmux 3.6` answer.
D5 sends a subtest that sets process-global state to its family's serial test.

### [MEDIUM] Tier0 tests outside the admitted kinds still stay

**Location:** `_lym/plan/11-reedengine-redundancy-cut.md`, Intent steps 3 and 4.

**Issue:** Step 4 covers only tests that drive a fake tmux, and says a test in a hit file that drives none is outside it.
`config_test.go` and `state_test.go` hold no fake at all, and their tests, such as `TestLoadConfig_TemplateDefaultsResolve`
and `TestSaveState_ThenLoadState_RoundTrips`, are no table of a pure function.
The acceptance criterion's list of admitted tier0 functions names neither kind, and no card moves or deletes them.
Several carry `//testtiming:keep`, so deleting them is no way out.

## Rejected

- Destinations in cards 7 to 10, not a defect: every top-level test of every file and member they delete has one,
  read against the files whole, `TestListSessions_RealTmux` included.
- Platforms in cards 6 to 10, not a defect: each test from a constrained file has a `runtime.GOOS` skip,
  and the symbols those tests take from outside their own files come from untagged files or from card 6's pty pair.
- Card 11's file list, not a defect: it matches what its search finds today.
- Not raised, unchanged sentence and not BLOCKING: card 9 says every subtest attaches a client, reads every client
  or sets a global option, and keeps a key of its own as `newIntegrationEngine` gives it today.
  `TestMarkPaneRemoteControlOn_AnUnknownPaneIsAnErrorNamingThePane` and `TestMarkRemoteControlOn_MarksTheStrandsPane`
  do none of the three and run on the shared server (`remotecontrol_integration_test.go:153`, `:171`),
  as does `TestClientAgentPane_ReadsTheMarkAndReportsWhatItCannotRead` (`:89`), which attaches a client.
- Not raised, unchanged sentence and not BLOCKING: card 7's sharing rule leaves a `PackageServer` subtest where it is,
  which includes `TestRepairNames_OnRealPanes`, though it attaches a client (`namerepair_integration_test.go:101`)
  and D4 gives such a subtest its own key.
  The test proves what it proves today.

## Focus departures

- "Search the untagged _test.go files for installFakeTmux and installIfAbsentTmux and read each hit":
  I ran the search, with card 11's wider pattern, and compared the file list, but did not read each hit's test bodies.
  Card 11 step 4 applies one rule to every fake-driven test, and this incremental round raises nothing new on unchanged text.
- "Cards that delete or empty test files, the reedengine tier2 cards 7 to 10 first: read each deleted file whole":
  I read the reedengine tier2 files whole.
  For the reedcli cards I only listed the test names of the deleted files,
  since cards 15, 17 and 18 are unchanged and can take no new finding below BLOCKING.
