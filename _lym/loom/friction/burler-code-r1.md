# Fixing code review round 1 (fabric rules into core)

Grouped per-finding commits went wrong once: `git rm` for F9's file deletion staged it at once,
so the F4 commit, made first, swept it in and does not compile.
Making every edit in one round before committing group by group makes this easy to hit.

One `lym gate test` call also failed on the hub's `gate.yaml` (`gate.gates.code-burler-fix`: scope `"own"` is not a known value).
The immediate re-run, as the refusal asked, loaded the config without complaint.
