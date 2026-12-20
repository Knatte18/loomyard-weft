---
round: 1
focus:
  - "internal/adoptcli/beamhub_integration_test.go, TestBeamHubFlow: compare each step with the deleted test it replaces (holdcheck_integration_test.go and the three removed from adopt_integration_test.go at 8114de8ba). Is every rule still checked, and can board entries, owners, holds, pairs or pause entries left by earlier steps make an assertion pass for a reason other than the one it names?"
  - "TestBeamHubFlow ownership sequence: the hub-check step records otherbox as the beam's owner and the --here step takes it over with Takeover. Do --here and the check-from-a-beam step still exercise the same starting states as their originals, which each began on a hub of their own?"
  - "internal/adoptcli/deploy_integration_test.go, TestReadDeployState: with one shared hub and a landing config committed only when it changes, does each row still decide its outcome from its own config and prime history, including when run alone with -run or after an earlier row fails?"
  - "Scope against the record: does any test in internal/adoptcli still build a hub, pair, repository or worktree per test or subtest that could be folded, including through helpers or testkit fixtures rather than direct hubforge calls?"
  - "Measure section of the record: does the change description, or the commit message of 380589f9e, state processes, git calls and top-level tests before and after, and is that where the record asks for it?"
  - "References to the deleted file and test names: check whether any live document or comment still points at them, such as docs/research/no-fake-other-modules/loom-landing.md naming holdcheck_integration_test.go, and settle whether that document is a dated record or one the change must update."
  - "New and edited comments and names (file header of beamhub_integration_test.go, the TestBeamHubFlow and TestReadDeployState comments, step names, the package move from adoptcli_test to adoptcli): do they match the code and the repository's comment and test conventions?"
---
