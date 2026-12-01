```yaml
lens: fix-claims
outcome: reported
```

Task: check that every bound, count or fact the fixer's support-log "Round 4" section adds holds at HEAD.

The base figures hold at HEAD `0e4f21e36`: 140 non-test engine files, 34,584 lines, 7,714 comment lines, and `doc.go` at 757 lines.

The section's arithmetic holds:
- The runner-files row is 2,228 + 4,525 − 160 = 6,593, written "about 6,590".
- The other-files row is 15,591 − 375 − 235 − 825 − 2,000 + 1,819 + 60 = 14,035.
- The engine is 23,628, written "about 23,600".
- Fabric is 45,329 to 45,829, written "45,300 to 45,800".
- The gap to 17,500 is 6,128, written "about 6,100".
- With the 1,879 comment lines cut, the engine is 21,749 and the gap 4,249, written "near 21,700" and "about 4,200".
- The claim that the runner row keeps no comment lines holds: it is built only from the code-and-blank columns.
- The round-3 row of 5,233 cannot be derived from its stated inputs, as the section says.

LOW — changed text: "The round-3 figures of 1,900 and 4,800 rested on the 5,233 row; the gap the record must close is this wider one."
Summary: only part of this is true. The 4,800 came from the 22,300 central estimate. The 1,900 also rested on round 3's "Cutting every remaining comment line takes off about 2,800 more". The new section quietly uses 1,879 comment lines in place of that 2,800 and never says why.
Evidence: support log, Round 3: "Cutting every remaining comment line takes off about 2,800 more, which leaves the engine near 19,400" and "or about 1,900 once every comment line is gone". Round 4: "The comment lines left in the measured files are the 1,879".

Created no throwaway repositories.

Tool calls:
- Ran one Bash recount of the engine's non-test files, lines, comment lines and `doc.go` at HEAD. My context held only the reported figures, not a measurement.
