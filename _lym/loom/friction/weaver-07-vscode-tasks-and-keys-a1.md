Card 7 (vscode-tasks-and-keys): reading the card's test list against the tests that pin the tasks.

The card's Edit list names the tests to change, but two more tests asserted the old single-task count and broke on the change: `TestWriteConfigFallsBackToBareName` and `TestWriteConfigLeavesUndecodableSettingsAlone`. I updated both to expect two tasks, which the card did not list. The card's Commit line also gives a subject that differs from the `N: <name>` form the prompt asks for; I used the card's own Commit line.
