# Gate peer start and the boot unit on an accepted hub

`machine-start-fa-followup-a9db22` · Task · enhancement, farm · draft

Depends on: [`farm-gate-drops-update-files`](design-farm-gate-drops-update-files.md), [`machine-start-farm-on-non-farm`](design-machine-start-farm-on-non-farm.md), [`farm-faults-are-infra-faults`](design-farm-faults-are-infra-faults.md)

On a machine that serves no peer's hub, `lym peer start` (internal/peercli/start.go keepAndStart) still keeps and starts the own-user farm server and runs its swap probe, because it gates only on own-user mode and ServingOff. It exits non-zero when that start fails. The enabled farm-server unit (lymnet/farmserve/units.go OwnUserServerUnit, WantedBy=default.target) probes again at every boot. Neve is one such machine: it only uses septim as its farm and keeps its own swap file. There is a second gap: `lym machine start` now starts the server only while an approved peer has an accepted hub, and internal/peercli/approve.go starts no process. So a machine without a usable unit that approves its first hub gets no server until the next start. Wanted: gate keepAndStart's OwnUserServer start and unit keep on an accepted hub, as `lym machine start` now does. Also, have `lym peer approve` start the own-user server, or name `lym machine start` as its next step, when it adds the machine's first accepted hub. The machine-start-farm-on-non-farm run left this out because its Goal covers only `lym machine start`.

The arbiter of run machine-start-farm-on-non-farm left this work outside the run when it ruled finding F3 of round 1 at Code-Bouncer: Accept the gap. The Goal covers only `lym machine start`, so `lym peer start`, the boot unit and `lym peer approve` stay as they are in this run, and the work goes to a follow-up note.
