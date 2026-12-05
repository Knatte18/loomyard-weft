```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to the decision that asks for it.

**Decisions (the `## Goal` points and the `Added after Discussion` entry)**
- **G1 (Seen):** Ctrl+C twice ends the orch alone and leaves the hub running with no orch. This states the problem; G2, G3 and A1 build on it.
- **G2 (body):** ending a beam's orch ends the beam. A1 replaces this rule.
- **G3 (body):** ending the prime's orch must not take the prime's dobby down by accident. The watcher relaunches the prime's orch from its last handoff, and the relaunched orch tells the operator how to stop the whole hub, as `lym area stop` does.
- **A1 (Added after Discussion, parent):** the watcher relaunches any orch that ends, a beam's as well as the prime's, from its last handoff. The relaunched orch tells the operator how to end the beam (its stop button) or the whole hub (`lym area stop`).

**Changes and the decision each traces to**
1. **The watcher reads whether a strand is live, exited or down.** `StrandPresence` and its constants in `internal/orchengine/restart.go`, the `Session` interface and `tick` in `internal/orchengine/watcher.go`, and `strandPresence` in `internal/orchcli/session.go`. Traces to G3 and A1: the watcher must tell an exited session from a deliberately removed strand. Held, retiring and untracked strands read down, so `lym beam stop` and `lym orch stop` still end the watcher.
2. **The watcher relaunches an exited session.** `strandNotLive` and `OrchRestart.Exited` in `restart.go`; `relaunchAfterExit`, the `beamSlug` extraction and the wiring in `internal/orchcli/watch.go`. The note argument through `restartForWatcher`, `relaunchOrch` and `relaunchStrand` reaches `launchOrch`'s prompt. Traces to G3 and A1: fresh relaunch from `LastHandoff`, for the prime and for a beam. The owner check that runs first is the existing behaviour for a beam another machine owns, so a new path cannot bypass it. On exit, no path stops a beam's dobby, which matches A1 over G2.
3. **A launch-time guard: `exitRelaunchMinUptime`.** Traces to G3 and A1 as a safety on the relaunch they ask for. It stops a session that cannot stay up from relaunching forever. It is an implementation choice inside the decision, not unrequested scope.
4. **The note stencil.** `contracts/stencils/orch/orch-template-exit-relaunch.md`, its entry in the `contracts/stencils/stencils.go` registry, `RenderExitRelaunchNote`, and `fill` taking optional markers in `internal/orchengine/prompt.go`. Traces to G3 and A1: the relaunched orch tells the operator about the beam's stop button and `lym area stop`. It also names the prime's stop button for a hub that runs in no area. That is still "how to stop the whole hub" (G3) and adds no new behaviour.
5. **A stop button for the beam.** `stop` in `reed.buttons.beam` in `internal/reedengine/template_posix.yaml` and `template_windows.yaml`, with the expectation in `internal/reedengine/config_test.go`. Traces to A1, which makes "the beam's existing stop button" the way to end a beam. The button did not exist before this diff (the beam group carried code, terminal, agent, distill, refresh, merge-in and land). Adding it is what makes A1's rule and the note true, so it is licensed by A1 rather than unrequested. The change description says this openly ("That button did not exist, so this change adds it").
6. **Docs and the ratchet.** `internal/orchcli/doc.go`, `internal/orchengine/doc.go`, the new file-header text in `restart.go`, and the ratchet lowered to 1462 in `cmd/lym/filelength_test.go`. Forced by changes 1, 2 and 4: the docs went stale, and `watcher.go` shrank.
7. **Tests.** `restart_test.go`, `watcher_test.go`, `watchloop_test.go`, `watch_test.go`, `start_test.go` and `prompt_test.go`. Forced by changes 1, 2 and 4: the interface was renamed, and the new behaviour needed tests.

**Which changes build each decision**
- **G1:** changes 1 and 2 remove the situation it describes.
- **G2:** superseded by A1. No change stops a beam's dobby on orch exit, which is correct under A1.
- **G3:** changes 1, 2, 3 and 4. The prime's dobby is untouched on exit, and `lym area stop` and the prime's stop button stay as the deliberate way to stop the hub.
- **A1:** changes 1, 2, 3, 4 and 5.

**Findings**

None. Every change traces to G3 or A1, or is forced by a change that does. Every decision is built by at least one change.

One borderline call, which I don't raise as a finding: A1 calls the beam's stop button "existing", and the diff creates it (change 5). Without the button, A1's rule and the note would point at nothing. So I judged the button required by A1, not scope beyond it.

**Tool calls:** none. My context already held the diff, the decision record, the change description, the commit log and the button templates.

**Throwaway repositories created:** none.
