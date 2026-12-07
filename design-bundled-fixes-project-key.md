# Board config names the bundled-fixes project in a structured key

`bundled-fixes-project-key` · Task · enhancement, dobby

Depends on: [`autonomy-executors`](design-autonomy-executors.md)

## What was seen (2026-12-07)

Run autonomy-executors dropped the release exception for the project the hub board rules name for bundled fixes: such a task now waits for every draft member of its project. The board config has no structured key naming that project, so the release cannot tell it apart. The parent accepted the drop for that run.

## Idea

Add a board config key naming the bundled-fixes project, so the release treats its tasks as released on their own again.