# Set the Python hub's rename tool rule and rename check

`python-rename-to-followup-f1b2d0` · Note · enhancement, config, profiles

The F3 ruling of run python-rename-tool-runnable has lym warn when a hub lists a rename rule but no rename check. The Python hub still holds its old rope rule and no check, and a task session cannot write hub-wide config. From the prime, set language.rename_tools to the rule docs/python-hub.md shows (rope through `uv run --no-project --with rope python <script>` from the worktree root) and language.rename_checks to `uv run --no-project --with rope python -c "import rope"`.

The arbiter of run python-rename-tool-runnable left this work outside the run when it ruled finding F3 of round 1 at Code-Bouncer: In scope, option (b) as a notice: when language.rename_tools lists a rule, language.rename_checks is empty and a card holds a symbol Rename pair, the batch goes ahead but begin-batch, recover-batch and Weaver (before its first strand) report a warning that the rename tool was not checked, naming language.rename_checks (rendered through languageconfig.RenameChecksKeyName) and the way to set it with "lym config language" from the prime. This warning does not refuse the batch.
