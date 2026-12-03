verdict: fixed

## Parent changes

## Fixes

- f23669b94 — `TestClaude_AccountOverview/WhileTheHubListsLettersAnAccountNoneMapsToIsLeftOut` came in from main expecting window_room 90 under the old five-hour target of 85; with the task's target of 95, account A at 40 % over a half-hour horizon scores (95 − 40) / 0.5 = 110, which the sibling row already expects, so the row now expects total 110 and window_room 110. The tier-2 gate on `./internal/shuttleengine/claudeengine` passes: 1186 passed, 0 failed.
