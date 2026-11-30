```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check of the F1/F2 fix (did it cover every member of each finding's set?).

Unchecked findings: none. F1 and F2 are both covered at every site I found. The only other places naming the test are a dated measurement report under `docs/research/speed/`, which owes no change, and the summary.

- **LOW** — `_lym/landing/summary.md`, "What changes" (text the new table row and design bullet reach but the fix left as it was).
  - The section opens: "The test now checks the deadline each request goes out under, not whether the request beats that deadline."
  - Its bullets say a recording inner transport "passes the request on to the real loopback server", and that the gate's `Now` seam "reports every hold as exactly one minute, and the client timeout is one hour. A held request then has a minute after the release to reach the server".
  - The new subtest "…is ended only by the moved deadline" does none of the first two: it uses a transport that blocks on the context, reaches no server, installs no `Now` seam, and asserts the error the call ends with rather than the sent deadline.
  - The fixer qualified the same claim in the test's doc comment ("Where a request reaches a server…"; "The subtest that waits out a moved deadline runs on a fake clock and reaches no server"), but not its twin in the summary.

Tool calls:
1. One `grep` for the test's name, the old subtest's name and the "pins the same rule" claim across `.go` and `.md` files. My context did not show which other files cite them.
