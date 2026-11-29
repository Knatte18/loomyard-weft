---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "Took the review's option (b) in place of its recommended (a). The world's runner sets no notifier, and `watchEditLoops` returns at once when `run.runner.notifier == nil` (internal/shuttleengine/editloop.go:151). Under (a), the `Claude.RecordEdit` stamp would be a production change that nothing in replay reads, so it would leave the edit-loop watch as untested as (b) does."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "Matched only the credentials file's token values (string values whose key names a token), not each string value. The file also holds short non-secret strings, such as the subscription type and scopes, that recur in screen text. Matching those would refuse every take, and a re-record cannot clear that. The raw and JSON-escaped forms and the every-byte scope are as proposed."
---

# Round 2 fixer-report — Discussion decision record

## Changes

All of them are in `_lym/discussion/decision-record.md`.

- **F1 (fixed):**
  - D2 now compares the worktree root through git's view: its tracked files, and the untracked files git does not ignore.
    That view never holds the git directory.
    It leaves out `.lym/` and `_lym` through the `.git/info/exclude` entries that `fabricengine.WireJunctionsWith` writes.
    I read that wiring, `internal/fabricengine/add.go:715` and the comment at `internal/fabricengine/mergestage.go:143`.
    That settles the review's unverified point about `hubforge`: a `hubforge` pair worktree is added through fabric.
  - The scratch directory is now a root only for the spec's output files (`shuttleengine.Spec.OutputFiles`).
  - The worktree-write kind's root list was updated to match.
  - I dropped the sentence that left out the run's directory.
  - New bound: an agent write to an ignored path, `.lym/` among them, outside the output files is neither recorded nor refused.
  - The D2 `tier0` criterion now reads "lym's writes under `.lym/` are no refusal".
- **F2 (fixed):**
  - D2's recorder watches the capture directory beside the tmux calls and snapshots when a new capture file appears.
  - Capture files carry a sequence number.
    D3's capture step takes that number by an exclusive `set -C` create, retried on the next number.
  - D4: hooks replay in capture order, and the file effects a hook's snapshot first shows fire before the hook.
    The bound for a write between the hook and its snapshot is stated.
- **F3 (fixed differently: option (b)):**
  - D3's bound no longer claims the variable feeds the edit-loop watch.
  - The bound now says edit records keep `Claude.RecordEdit`'s `time.Now` stamp in replay.
    The world's runner sets no notifier (`shuttleengine.Runner.SetNotifier`), so the watch returns before it reads them and stays untested.
  - D4's shared time base and its bound now cover the events file's stamps alone.
  - The Scope Out line and the D3 criteria are unchanged from the record's prior state.
- **F4 (fixed):**
  - D6's fixture now holds the row and the fix review's fixer change.
  - Each `internal/landingshed` scenario runs under `loomshed.NameFinalize`.
  - `fixer-fixed`'s gate file and edit pass `FixCap.Exceeded`: no test file by `planparser.IsAnyLanguageTestFile`, no `testdata` path, no gate or build-configuration file, no test skip or build constraint, and within `landing.finalize_fix_max_lines`.
  - D7's fix-review rows build `fix-review-rejected`'s fixer change from the kit, in place of `recordFixerChange`.
    That change touches a test file, so it is past the caps.
- **F5 (fixed differently):** The Constraints' secret refusal now matches:
  - each token value of the credentials file;
  - each account variable's value;
  - in raw and JSON-escaped form;
  - over every recorded byte: tmux answers, hook payloads, provider files and worktree writes.

## Self-check

- fix-claims, LOW: the git directory was credited to the exclude entries. **Fixed:** D2 now says git's view never holds the git directory.
- fix-consistency, LOW: D4's "covers hook stamps alone" was stale against the edit-record stamps. **Fixed:** this was resolved by the F3 switch to (b), and the bound now names the events file's stamps alone.
- fix-proposal, MEDIUM: F3's option (a) buys no tested behaviour because the world sets no notifier. **Fixed differently:** I reverted (a) and applied (b), as in F3 above.
- fix-proposal, MEDIUM: F5's every-string-value match refuses on non-secret values. **Fixed differently:** the match is narrowed to token values.
- fix-proposal, LOW: F1's bound names only `.lym/`, but every ignored path goes unrecorded. **Fixed:** the bound now names ignored paths, `.lym/` among them.
- fix-proposal, LOW, merged with fix-way-forward, LOW: the sequence number's source was unstated for concurrent hooks. **Fixed:** D3 names an exclusive `set -C` create retried on the next number.

## Disputed

None.

## Deferred

None.

## Rulings

None.
