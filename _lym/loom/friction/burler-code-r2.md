# Fixing round 2 of the ask-state code review

The hook-capture test runs the installed `lym` from the session's hooks, not the tree's build.
A recording of a change that adds a hook verb therefore holds none of that verb's lines, and nothing in the test says so.
The test also searches only `~/.claude/sessions` for registry entries, so under another config directory it reads `none` as if that were Claude's behaviour.
