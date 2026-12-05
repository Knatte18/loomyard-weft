```yaml
task: area-account-dir-trial
notes_read:
  - Darn-Write.md
issues:
  - https://github.com/Knatte18/loomyard/issues/396
  - https://github.com/Knatte18/loomyard/issues/397
```

Issue 396 covers the research entry that leaves unclear who runs trial programs and from where.
Issue 397 covers the shell guard denying `rm -rf` of a tmp path whole while allowing `rm -r`.
The `head` pipe that killed the trial program before its cleanup is the task's own code, so it was dropped.
