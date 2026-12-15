## Fixed

- PATTERN.md overview was 15569 bytes, past the 15564-byte headroom line.
  The `PATTERN-tent-git-writes` entry now says "either store's objects" instead of "the code or records store's objects".
  PATTERN.md is 15556 bytes, committed as `fix: shorten the tent-git-writes entry to fit PATTERN.md's headroom`.

## Left

- `lym gate test --gate darn-write` now stops with: the `//lym:only` marker of `TestAgentFiledIssues_NoCreateIssueOutsideSelfreport` in `cmd/lym` names the gate key `parent-align`, which `gate.gates` does not hold.
  The report does not list it and my edit did not cause it, so I did not chase it.
  Because of it, no test ran after my fix.
