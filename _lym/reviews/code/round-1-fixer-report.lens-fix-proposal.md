```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review proposals the fixer carried out (fix-proposal lens).

1. **LOW** (F5 proposal), in the `FreezeRefusedError` doc (`freeze.go`), `doc.go` `# Tented starts` and the Refusal bullet of `summary.md`: "its line names the cleanup" is false for one of the two cases it covers. When the registration lock stays held, tenter's line names no cleanup. It says to continue a stopped process with SIGCONT, or to run the command again once the start has ended (`tenter cli/freeze_linux.go:310-313`). Only the orphaned or unsettled line names a cleanup (`:320-324`). "Its line names the way forward" holds for both.

2. **LOW** (F1 proposal), in `freezeStartRefusedForEAGAIN` and its use in `runAttempt`: a 125 refusal from creating the command's cgroup can carry EAGAIN without any process start being involved. As I understand the Linux kernel (not checked here), `mkdir` in cgroupfs returns EAGAIN when `cgroup.max.descendants` or `cgroup.max.depth` is exceeded. tenter wraps that error in `freezeCgroupRefusal("create the command's cgroup …", err)` (`freeze_linux.go:405-407`). Such a lasting limit would be tried 4 times, recorded as a host spawn refusal, and returned as a plain EAGAIN error. That contradicts the `FreezeRefusedError` doc, which says a failure to make the command's cgroup is that refusal. The way-forward line stays in the message. Narrowing the match on 125 to tenter's "start the command in the cgroup" line would avoid it.

I found no breaking case for the F2, F4, F6, F7, F8 or F9 proposals. I created no throwaway repositories.

Tool calls:
- One `grep` for tests that read `PATTERN` `Rule:` lines, to see whether the longer F9 Rule line breaks one. My context did not show which tests read them, and none of the matches bears on that line.
