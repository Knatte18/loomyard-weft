```yaml
lens: fix-consistency
outcome: reported
```

Task: check that the F1–F4 change set agrees with its surroundings (lens fix-consistency).

One finding:

- **LOW.** Changed text: `_lym/landing/summary.md`, the new three-line "It asserts that no late child exists before `Down`, …" sentence in the "force-kill check moves" bullet.
  - **Summary:** the second line break falls inside a list, against the line-break convention the rest of the bullet follows.
  - **Evidence:** the text reads "every pane descendant in the engine's snapshot / and the late session member are gone when `Down` returns." This splits a compound subject from its verb. The prose rule says "Never break mid-phrase", and says to rewrite an over-long sentence as shorter sentences.

Everything else I checked agrees, with no finding:

- The new `reapExitTimeout` doc matches its other mentions: the `reapTimeout` field doc, the `ReapSession` "Zero selects reapExitTimeout" line and the summary's "`New` sets to `reapExitTimeout`".
- The test's doc comment, file header and `forceKillReapTimeout` comment still hold with the new assertions.
- The summary's new claims match the test's checks, and its 3.5 s run note is still consistent with them.

I made no tool calls.
