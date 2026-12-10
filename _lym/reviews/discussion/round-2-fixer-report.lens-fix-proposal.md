```yaml
lens: fix-proposal
outcome: reported
```

Lens fix-proposal: I challenged the two proposals the fixer carried out, F1's 6 s serial sum bound and fold rule and F2's rules over every call, along with the D11 wording.

Proposals checked:
- F1 (1): measure each serial test alone with `-run`. It holds. Go runs serial top-level tests one at a time, before the paused parallel tests resume, so a time read inside the package matches a time read alone.
- F1 (2): a 6 s sum bound and the wall-time floor in D1's rationale. It holds as a lower bound but is incomplete for the "fits D1's 12 s" claim (finding 1).
- F1 (3): delete the fourth Open risks bullet. It holds. Every serial test read at most 0.90 s at `ba53a2d4d`, so no test needed its own bound.
- F1 (4): serial steps over one hub shape may share one test and one hub copy. No case found where this breaks. `t.Setenv` in a serial test, or in its non-parallel subtests, lasts to that test's end, and a shared test stays held to the 1 s bound.
- F2: apply the overlap and load rules to every prescribed call, and write "overlap rule and load rule" in D11. It holds for the timing calls but over-reaches on the trace call (finding 2).

Findings:

1. LOW. Changed text: D6, "so it fits D1's 12 s beside a 6 s parallel flow", and D1's rationale, "bounded below by the summed time of its serial top-level tests plus its longest parallel test".
   Summary: the sum counts only the serial tests' `--- PASS` lines. It leaves out other serial wall time, so 6 s + 6 s does not show the package fits 12 s.
   Evidence:
   - The part of each parallel top-level test before its `t.Parallel` call runs serially, beside the serial tests. Any hub copy or setup made there is serial time that no `--- PASS` sum D6 defines counts.
   - The package's `ok` line also includes binary start and the once-per-binary template builds D7 names ("each registration is built once per binary"). Those land outside any serial test's line or inside whichever test first copies the template.
   - With 6 s + 6 s = 12 s exactly, the bound leaves no room. The rationale is still a true lower bound, but the "fits" sentence overstates it.

2. LOW. Changed text: D1, "The overlap and load rules hold for every call this record prescribes, the `-run` alone calls included."
   Summary: the sentence also catches D1's `GIT_TRACE2_EVENT` call, whose git process count does not depend on load or overlap. It now has to be repeated under the load rule that Open risks says "may turn away most calls".
   Evidence:
   - D1: "One more tier1 call runs with `GIT_TRACE2_EVENT` set … and states the git processes the package starts."
   - Open risks: "D1's load rule may turn away most calls, since the machine's load ran above its core count through the study."
   - The reviewer's proposal named the timing calls ("every call D1 and D11 prescribe, the -run alone calls included"). Its purpose was timing, so the trace call's count gains nothing from being gated.

I made no extra tool calls and created no throwaway repositories.
