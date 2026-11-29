```yaml
lens: leanness
outcome: reported
```

**Leanness lens — findings**

1. **LOW — D2 Rationale carries a rejected-alternative argument.**
   "Recording effects and not commands keeps replay from running arbitrary recorded shell." argues against replaying commands, which the support log's `## Rejected alternatives` already holds. The decision text itself already says "A shell command the agent ran is never replayed", so the Rationale sentence can go from the record.

2. **LOW — `## Scope` Out duplicates D9's list.**
   The Out bullet lists `landingshed`'s fixer seat fake, `mergeresolve`'s `shedfake` tests, the other `shedfake` shuttle users and `tmuxrec`'s `shuttlefake` engine; D9 lists the same four. Scope can say "other packages' session fakes (D9)" and leave the list to D9.

3. **LOW — The tier3-by-parent fact is stated three times.**
   `## Auto-mode assumptions` ("will run the three tier3 recording tests"), a Constraints bullet ("the run asks its parent to run each recording test") and the first Open risk. Keep the Constraint and the risk; the assumption bullet adds nothing the plan writer acts on.

4. **LOW — Two Constraints restate elsewhere-held content.**
   The `PATTERN-test-isolation` bullet copies the full import-ban list, which the plan writer gets from the PATTERN itself; "no non-test kit file spawns or imports a spawning kit, save D5's exemption" suffices. The `tmuxrec` bullet ("matches a call by its arguments and standard input… fails an unanswered call") repeats D1/D4; only "`reedengine.Outside` is exported" is new and should stay.

5. **MEDIUM — `## PATTERN changes` bullets for two entries prescribe an unchanged overview line.**
   The `PATTERN-test-isolation` and `PATTERN-shuttle-provider-seam` bullets restate the current overview text verbatim; their real change is background-only and lives only in `## Notes for the plan writer`. A `changes` bullet with identical text reads as a no-op to Webster's card. Either keep the bullets and move each background change into D8 (Notes is "never a completeness requirement"), or say in D8 that these two edits are background-only. Completeness-before-leanness: the background edits are requirements, so Notes is the wrong home for them.

6. **LOW — `## Notes for the plan writer` repeats `## PATTERN changes`.**
   The "below the one module reaching it" → "below the modules reaching it" overview edit is already the `PATTERN-test-stand-ins` bullet.

7. **LOW — Last Notes bullet duplicates `relevant.md`.**
   The `prreview_session_test.go` pointer repeats `relevant.md`'s entry for `internal/landingshed/prreview_session_test.go`, which is the head-start list; cut it from the record.

8. **LOW — D3's acceptance criterion may ask for a redundant test.**
   "an engine set built with no caller seams launches as today … `tier0`" — the engines' existing Prepare/launch tests and the parity manifest test likely already pin the launch shape and the minted id; per `PATTERN-test-speed`'s test economy this should be an assertion folded into an existing test, not a new test. Emphasis on wording, not a call to drop the bound.

No further tool calls made.
