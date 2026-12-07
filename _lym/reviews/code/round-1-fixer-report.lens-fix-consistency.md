```yaml
lens: fix-consistency
outcome: reported
```

Task: check that the change set agrees with its surroundings (fix-consistency).

**LOW**
- **Changed text:** `docs/research/area-outside-needs-survey.md`, "What the rig changes": "After the walks, the test's ssh command was restricted to the files under `$HOME/.ssh`, so a new walk does not reproduce the `$REALHOME/.ssh` rows."
- **Summary:** The sentence leaves out a second thing a new walk will no longer reproduce, ssh's read of the system config.
- **Evidence:** The new command in `gitNetwork` passes `-F "$HOME/.ssh/config"`, and `-F` also makes ssh ignore `/etc/ssh/ssh_config`. The report's "programs, system files and devices" table still lists `ssh/ssh_config` among the `/etc` needs, and the git-network step is the walk's direct ssh call.

I found no other disagreement.

I made no further tool calls and created no throwaway repository.
