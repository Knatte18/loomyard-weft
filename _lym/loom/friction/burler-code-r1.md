# Fixing code review round 1 of cut-gatecli-tests

Edit dropped the trailing space of a `new_string` that ended in one, such as `for ` or `:= range `, and joined it to the next token.
This broke the deliberate red-check break twice, once as a build failure on the farm and once as a leftover diff after the restore.
An `old_string` and `new_string` that end on the following token avoid it.
