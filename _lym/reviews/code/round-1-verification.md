---
round: 1
entries:
  - key: freeze-start-refusal-loses-host-git-refusal
    status: closed
    finding: F2
    reason: "0765d85ac (refined by ec2fb12a4): HostGit.asRefusal in internal/fabricengine/hostgit.go maps a *FreezeRefusedError whose Stderr passes tenting.RefusesPolicy (tenter v0.10.0's 'run tenter approve') to HostGitRefusal, and openHostGitAt applies it to a failed runner.Start()"
---
