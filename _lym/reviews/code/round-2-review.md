---
verdict: BLOCKING
findings:
  - id: F1
    carries: F1
    severity: BLOCKING
    class: design
    location: cmd/lym/csharpfixtures_integration_test.go:76
    summary: The arbiter's ruling asks for a new commit with a Root-Cause trailer naming lym.test's own ~3 GB plus a Go link process as what passes 4096 MB; neither fix commit (1e0661ed, 53948e18) carries one, so the range's only Root-Cause trailer is still cf9a7794's processor-count cause, which the farm kill lines contradict.
    fix: "Add a new commit on the branch, never an amend (git commit --allow-empty when no file needs to change), whose message claims no memory bound and carries a trailer of the form `Root-Cause: the cmd/lym test binary lym.test holds 3032-3055 MB itself and a Go link process it starts holds 646-659 MB, which together pass gate.memory_quit_mb's 4096 MB on the farm; the C# fixture compile (dotnet 176 MB, csc 95-113 MB) is a small share and its memory does not follow the host's processor count`. The figures come from the memory guard's kill lines in _bolt/.lym/gate/runs/20261214T074050Z-tier1-4126245.log, 20261214T074914Z-tier1-100817.log and 20261214T113545Z-tier1-2645478.log. The two settings in cmd/lym/csharpfixtures_integration_test.go stay as they are, per the ruling."
prior:
  - id: F1
    status: open
    answer: "The ruling arbiter-r1-4d1253 chose option (b): the settings stay and the farm tree may stay over the limit, but a new commit must carry a Root-Cause trailer naming lym.test's ~3 GB plus the Go link process. git log d9c0253a..HEAD shows no such trailer: 1e0661ed and 53948e18 carry none, and cf9a7794's trailer still blames the processor count."
  - id: F2
    status: resolved
    answer: The comment at the -maxcpucount:1 argument is gone, and runDotnet's doc now states the csc runtimeconfig's server collector and that DOTNET_gcServer=0 moves each .NET process to the workstation collector, with no claim that the compile stays under the limit or that the build would start a node per processor.
  - id: F3
    status: resolved
    answer: The Cause section's figures match the three kill lines (tree 4168-4209 MB, binary 3032-3055 MB, 8 processes 1135-1154 MB, link 646-659 MB, dotnet 176 MB, csc 95-113 MB), the build measurement names its process count, and the Change section says nothing measured shows the change bringing the farm tree under the limit.
---

### [BLOCKING] The ruled Root-Cause commit is missing, so the range still states a cause the kill lines contradict

**Location:** `cmd/lym/csharpfixtures_integration_test.go:76`, fix site the branch's commit history (a new commit)

**Issue:**
The three farm kill lines each name the same split:
lym.test held 3032, 3032 and 3055 MB itself, and of the 1135-1154 MB its 8 processes held, a Go `link` held 646-659 MB, `dotnet` 176 MB and `csc` 95-113 MB.
The compile's share, about 270-290 MB, cannot by itself account for the 72-113 MB excess over 4096 MB once the binary and the linker hold about 3.7 GB.
The run's ruling `arbiter-r1-4d1253` accepts that `-maxcpucount:1` and `DOTNET_gcServer=0` leave the farm tree over the limit.
On that condition it asks for a new commit whose Root-Cause trailer names lym.test's own memory plus the Go link process,
and for the change description and comments to claim no memory bound.
The change description and the comments now meet that condition.
The commits do not:
the only `Root-Cause:` trailer in `d9c0253a..HEAD` is cf9a7794's, which says the compile's memory scaled with the host's processor count,
and the two fix commits carry no trailer.
cf9a7794's subject and body also still claim the change bounds the compile's memory and keeps it the same on every host, with no figures;
it cannot be amended, so the new commit's trailer is what corrects the record.

## Focus departures

None.
The first entry is settled in F1: the diff bounds only the compile, which the kill lines show is a small share,
and the parent's ruling accepts the two settings as the means while the trailer stays owed.
On the second entry, the comment at the `-maxcpucount:1` argument no longer exists.
runDotnet's doc states that the csc runtimeconfig asks for the server collector, that every process the test starts counts toward the binary's limit, and that the variable moves each .NET process to the leaner workstation collector.
The kill lines bear out the second statement, and the about 3 MB saving the change description reports bears out the third.
The doc claims no node-count effect and no bound.
On the third entry, the change description's Cause and Change sections carry figures that agree with the kill lines,
and they no longer claim memory growing with the host or staying the same on every host.
