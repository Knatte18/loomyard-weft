---
round: 1
focus:
  - "internal/farmserve install path: does the apt-get update and install argv and environment match D8 exactly (DEBIAN_FRONTEND=noninteractive, DPkg::Lock::Timeout=300, --no-install-recommends), with the 300 s bound a named constant and the 5 s update retry while output names a held lock, all within one bound?"
  - "Package-name rule and Go version bound: is every caller-named package checked against [a-z0-9][a-z0-9+.-]* before it reaches the argv, and is a package name starting with '-' or carrying another option shape refused? Is the Go distribution kept only under the Go directory named by version, with no path escape through a version string or a link target?"
  - "GOROOT send with links resolved: do symlinks whose targets lie outside the root (src as a relative link out of it), link loops and dangling links unpack safely on the server (unpack.go path containment, size or entry limits), and is the distribution used by the next run?"
  - "Ordering and failure paths: does the install run before any grant, does a failed install mark the farm down for that caller with the package and cause, and does a failure for one caller leave other callers and later hellos unaffected? Does the git and tmux floor check (toolfloor.CheckGit, CheckTmux) trigger an install when it fails?"
  - "Wire protocol: the bump to protocol 3 across farmwire (hello fields, Provision message, doc.go), and whether the listener and server in farmlisten and farmserve agree on every changed message, including old-peer handling."
  - "Constraints in the record: paths only in internal/lymdirs, spawns logged and waited on, loops waking at most once a second with backoff (PATTERN-daemon-wakeups), git calls through gitexec and gitrepo, new gate.farm.packages key classified in the gate ConfigSpec (gateslot config, keynames, template.yaml)."
  - "Test economy and honesty of stand-ins: the apt-get stand-in answers committed recordings only and is never hand-written; SOURCES.md names source, date and version for each; the tier1 contract test compares real apt-get update and apt-get -s install exit codes and output with the recordings; tests assert independent literals, not values computed by the code under test; any assertion loosened in a test existing at the review base needs a Loosened-Check trailer."
  - "Scope against the record: farmserve, farmlisten and farmwire are the named packages; check the changes in gatecli, gateslot, gitexec and lymdirs are licensed by the record, and that nothing in the diff names the tooling that wrote it."
---

Seeded from the decision record's D8, its constraints and acceptance criteria, and the diff stat of the review range.
