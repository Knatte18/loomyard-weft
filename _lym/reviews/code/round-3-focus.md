---
round: 3
focus:
  - "internal/dobbyengine/runstall_test.go#newStallHarness: does it still assign Severe.DeclaredWait, VerifyMarker, TimingMedians or RowPhase to hand-written closures, when internal/beamcli/dobbydeps.go severeDeps fills them in production from battencli.DeclaredWait, battencli.VerifyRunning, timingMedians over reportcli.ComputeTiming and reportengine.RowPhase? Settle whether PATTERN-test-stand-ins is met for each of the four, or whether a Pattern-Departure trailer on a commit of the range names the entry and gives a reason."
  - "internal/battencli/dobbynotice_test.go#TestVerifyRunning and writeRecord: does the test still write verifytree's marker as raw YAML rather than through verifytree's own writer? Settle whether the marker rows now reach the real writer, or whether a Pattern-Departure trailer on a commit of the range covers the stand-in."
  - "internal/beamcli/dobbydeps.go#timingMedians: does any test cover its conversion of reportengine's TimingReport.Phases into the dobby's medians (a nil Seconds read as zero, Runs carried over) and its failure on a cancelled context?"
  - "Any test the diff adds in this round to settle the three questions above: does it follow PATTERN-test-speed's tier rule and PATTERN-test-isolation's hermetic fixtures, and does it avoid duplicating an existing test's coverage?"
---

The three open keys of round 2 are restated as questions about the code as it stands.
