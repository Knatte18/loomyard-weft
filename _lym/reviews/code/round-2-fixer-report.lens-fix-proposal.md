```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the proposals the fixer carried out for F8, F9 and F10. No findings.

Cases I tried, judged from the code already in context:
- **F9:** re-running a row halted over a draft refuses again and leaves the draft. Releasing it and re-running claims normally. A cancel writes nothing over the draft. A draft beam project is still claimed.
- **F9, seed commit:** its write through `ClaimRunStart` has the same effect as before for a released entry.
- **F10:** for a cleared or other-word status, `clearRunClaim` writes nothing, and a second draft write passes once the run is cancelled or its record removed.
- **F8:** the moved assertion drops only the message substrings, which other rows still check, and the recorded red-check showed it fails without the seam.

Tool calls made: none.
