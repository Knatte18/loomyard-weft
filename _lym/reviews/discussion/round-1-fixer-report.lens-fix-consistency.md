```yaml
lens: fix-consistency
outcome: reported
```

Lens: fix-consistency. I checked whether the changed text still agrees with the decisions, criteria and cross-references around it. I found two LOW issues and created no throwaway repositories.

1. **LOW: D3's check leaves out the committer.** The fix changed D2's group-commit bullet and D3's re-parenting sentence so that each rebuilt commit keeps the committer's name, email and date, as the review's F10 asked. D3's new verification line was not updated to match. It still compares only "the same trees, messages, authors and dates". D2 says the folded prefix "keeps its commit ids from one squash to the next", and that rests on the committer name and email the rebuild now carries. A rebuild that writes the wrong committer would pass the check, get force-pushed and change every commit id. The check should also compare the committer of each commit after the cutoff.

2. **LOW: "They" in support-log Turn 3 now points at the wrong sentence.** The moved sentence "`git count-objects -vH` showed a 316.39 MiB pack and 225.16 MiB loose." was placed right before "They moved the design." "They" used to mean the pack-size figures, but now it reads as the count-objects figures. The F15 move took those figures out of the record because no decision rests on them, so the new reading is wrong. The moved sentence belongs after "They moved the design.", for example next to the later sentence about the 225 MiB of loose objects.

Things I checked that still agree:
- D4's retry list matches D5's new abort in step 2.
- Scope's line on the event record matches D8.
- The tier1 outcome on reflogs matches D7, now that D7 names `refs/remotes/origin/HEAD`.
- The Open risks gc line matches D7's new bound and Scope's line on the host's gc.
- The Notes bullet matches D5 step 4's `UpdateRemoteBranchLeased`.
- The D6 table rows match D6's bullets.
- The dobby criterion matches D8.

Tool calls: none; everything I needed was already in my context.
