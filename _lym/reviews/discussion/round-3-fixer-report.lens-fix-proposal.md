fix-proposal lens: I challenged the reviewer proposals the fixer carried out (F6 revival check, F7 landing way forward).

Proposals challenged:
- F6: the revival check probes reads, quotes the carve-out, and adds a tier1 revival row.
- F7: settle the run lock in D1, name what the host step does, drop the Open risks line, and add the tier0 halted-`blocked` clause.

**F6:** no findings. I built no case where refusing a revival whose tent can read the new directory is wrong. A revival from inside a tent does not migrate, which D4's line "A lym process inside a tent never reads the old place" already covers. The probe still opens old-place files that exist.

**F7, MEDIUM.** The changed text is D1's landing bullet: "the run halts `blocked` at Finalize and its driver lets go of the run", together with "`lym loom resume` is not the way forward". The Go driver does not simply let go of a blocked landing halt. It decides that halt in one of two ways:
- If the halt kind is transient and the settlement table gives it to lym, it reruns the landing once, inside its tent (`internal/sheddriver/driverules.go:295-296`, `landingrerun.go:20-35`).
- Otherwise it hands the halt back with the rule "a landing halt: only the orch's resume lifts it" (`driverules.go:297-298`).

So the hand-back sends the tented orch to `lym loom resume`, which is the step D1 says is not the way forward. Concrete case: a Go-seeded tented run reaches Finalize, the landing refuses, and the driver hands back to the tented orch. The orch runs `lym loom resume`. With no live driver, resume spawns a Go driver from the orch's process (`resume.go:159-167`). That driver keeps the orch's tent, so Finalize refuses again, and the cycle repeats until someone reaches a host shell.

D1 does not say:
- that the new tenting halt kind is not transient (outside `TransientLandingHalt`), so no rerun happens inside the tent;
- that the hand-back tells the orch to pass the host-shell `lym loom step --until-stop` to the operator instead of resuming.

Tool calls beyond my context:
1. A grep of `internal/sheddriver` and `internal/loomcli/drivewiring.go`, to learn what the Go driver does on a blocked landing halt; the context had only `resume.go` and `looplock.go`.
2. `internal/sheddriver/driverules.go:280-300` and `landingrerun.go:20-40`, to confirm the landing-halt rerun and hand-back rules the grep pointed at.

I created no throwaway repositories.
