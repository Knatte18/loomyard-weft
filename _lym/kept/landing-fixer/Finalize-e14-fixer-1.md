verdict: fixed

## Parent changes

## Fixes

- 04cab71b1 fixes `TestJobTexts_NoNewRepeatedLine`: main deleted `autonomy-verdict-held` and `autonomy-chase-relayed`, so the repeated-line list drops the chase pair's entry and renames the two verdict sets to the texts that still share their line, at the same count of 1.
- 948749b3f fixes `TestResearchPreamble_ListedReportsOpenWithThePreamble`: main's `tenting-dotnet-nuget-denied` index entry wrapped its description over three lines, and the index parser reads the outcome only from the line under the entry line, so the description now sits on the entry line.
