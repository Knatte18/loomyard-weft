```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review proposals that the fixer carried out (F1, F2) through the `fix-proposal` lens.

**MEDIUM: the 4.2 KB figure is given the wrong dates**
- **Changed text:** `docs/tenter-network.md`, "The same log shows a tented Claude Code session sending about 2 KB to untrusted hosts, and at most about 4.2 KB."
- **Problem:** "That log" is defined in the bullet above as the events of 2026-12-18 and 2026-12-19, and 4.2 KB does not occur on those days. This follows the review's proposed "with the same source".
- **Evidence:** the fixer's own jq runs over sessions with an `anthropic` route:
  - 2026-12-18 and 2026-12-19: `n` 32, max 2004.
  - Whole log, starting 2026-12-13: `n` 96, max 4178.

**LOW: the page suggests the budget made six starts fail**
- **Changed text:** `docs/tenter-network.md`, "21 of the 27 starts cut this way still ended with status 0."
- **Problem:** a reader infers that the other 6 failed because of the cut. This comes from the review's "ended with status 0" framing.
- **Evidence:**
  - The six status-1 starts began at 21:10:14, 21:10:40, 21:10:59, 21:11:27, 21:11:46 and 21:12:12 on 2026-12-18.
  - These match the six verify runs that `docs/research/trial-step3-rer-1b9c97-decisions.md` (the `cs` section) says failed on the vstest loopback bind.

**LOW: the stated cause is false for one restore**
- **Changed text:** `docs/tenter-network.md`, "No start in that log sent that much, because the `session_bytes` budget of 16384 then in force cut it first."
- **Problem:** not every start in that log was cut. The restore started at 07:44:59 on 2026-12-18 opened one tunnel, sent 2,566 bytes and was never cut. The sentence holds only for the 16-tunnel starts.
- **Evidence:** start `NQP3REQZJJSJ6MRVS7XSPMS3VL` has no `budget` event; see also `docs/research/tenting-dotnet-nuget-denied.md:113-114`.

F1: no findings.

Tool calls:
1. Searched tenter v0.13.1's `docs/network.md` for the budget rules, because my context held only the review's citation of line 301.
2. Read lines 296-306 of the same file to check the "every later untrusted tunnel is refused" wording, which holds.
