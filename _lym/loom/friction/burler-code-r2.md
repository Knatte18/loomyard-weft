# Fixing Code-Review round 2

Regenerating `settings-golden.json` with `lym gate test ... -update` went to the farm, reported a pass and wrote nothing back to the worktree.
Only `git status` showed it; `--host local` wrote the file.
A gate call that passes `-update` to a test binary should run locally, or say that the farm drops written files.
