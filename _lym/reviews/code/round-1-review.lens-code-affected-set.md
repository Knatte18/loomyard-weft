```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change, I listed what reads or asserts it and checked whether the diff keeps that consistent.

**Per change, the affected set and whether it is covered**

- **`farmwire.ProtocolVersion` 8 → 9.** The protocol-number assertions in `relay_test.go`, `socket_test.go` and `state_test.go` are updated. A search of `.go` and `.md` files finds no other "protocol 8". Covered.
- **`farmwire.Provision`, `RunRequest`, `Dependency` and the new `DependencyStream`.**
  - Writers: the listener's `provision` and the relay in `socket.go`.
  - Readers: `beginProvision`, `provisionPackages`, `runRequest` and `layOutTree`.
  - The field-name pin in `pairing_test.go` lists the new fields, and the `farmwire` doc covers them.
  - Covered.
- **`Dependency.Language` and `LanguageIn`.** Readers are farmserve's `missingDependencies`, gatecli's `splitMissingDependencies` and `farmDependencies`. The docs in `farmserve/doc.go` (grant) and `runmessages.go` are updated. Covered.
- **The `farmTree.Dependencies` signature.** `worktreeTree` is the only implementation; no test fake implements it. Its caller in `farmroute.go` is updated, and `runFarmAttempt` calls it with the new arguments. Covered.
- **`machine.provision(ctx, request, streams)`.** Its callers in `connection.go`, `apt_integration_linux_test.go` and `update_test.go` are updated. Covered.
- **The `gate.farm.toolchains` key.** `FarmConfig`, `farmFile`, `decodeConfig`, `ConfigSpec` (`FarmToolchainsKey`, category guard), `template.yaml`, `TestLoadConfig`, the template expectation in `TestRereadListenerConfig` and `docs/gate-farm.md` all carry it.
  - `docs/overview.md`'s farm passage does not: it still says the listener provisions the farm only for the hub's language.
  - Not fully covered: see finding 1.
- **The listener provisions extra toolchains and attaches them to each run.** The `farmlisten`, `farmserve` and `farmwire` package docs and `docs/gate-farm.md` are updated. `docs/overview.md` is stale (finding 1).
- **Lease requests carry extra-language dependencies.** The frame-cap refusal in `farmDependencies` now counts every language's dependencies but names only the hub's language (finding 2).
- **Repository rules.**
  - `PATTERN-gate-farm`: "toolchain and dependencies travel" still holds, since extra toolchains are toolchains.
  - `PATTERN-config-key-names`: the docs name the key in full (`gate.farm.toolchains`), and no comment or message names it in short form.
  - `PATTERN-file-length`: every touched production file is under 1000 lines (largest is `gateslot/config.go` at 901).
  - Covered.
- **Commit messages.** No `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers, and none is needed. Covered.

**Findings**

1. **LOW · consistency · `docs/overview.md:1075`**
   - The overview's farm passage still says the listener provisions the farm only "for the hub's language" and names `gate.farm.packages` as the only farm provisioning key.
   - It omits `gate.farm.toolchains`, the extra toolchains, and their libraries and dependencies, which this diff adds.
   - Evidence: `docs/overview.md:1075-1079`, read against `internal/gateslot/keynames.go:31-33` and `docs/gate-farm.md:142-147`.
   - Fix: add a clause there naming `gate.farm.toolchains`. Through it the farm also gets this machine's toolchains of other languages, their libraries, and the dependencies the worktree's lock files name in those languages.

2. **LOW · consistency · `internal/gatecli/farmchoice.go`, the frame-cap refusal in `farmDependencies`**
   - The refusal reads "the lease request naming the %d %s dependencies of the worktree", filled with `len(dependencies)` and the hub's `language`.
   - `dependencies` now also holds the extra languages' dependencies, so the message credits all of them to the hub's language.
   - It also hides that the extra languages' dependencies can push the request over the cap, which sends the whole run off the farm.
   - Evidence: the `farmchoice.go` hunk in diff piece `006-internal-gatecli.diff` (lines 1303-1317 of the combined dump), and the `farmDependencies` body read at `farmchoice.go` lines 236-275.
   - Fix: name the count without tying it to one language, or report each language's count.

Tool calls:
1. Searched for "protocol 8" references, other `farmTree` implementations, docs naming farm keys, the PATTERN-gate-farm rule and file lengths. The manifest held none of these.
2. A broader search for `Dependencies(` implementations in gatecli tests and the farm passages of `docs/overview.md` and `docs/gate-farm.md`, to confirm no test fake and locate doc passages the manifest lacked.
3. Read `docs/overview.md:1070-1095` and the toolchain lines of `docs/gate-farm.md`, to judge whether the overview's provisioning text is stale.
4. Searched the PATTERN-gate-farm background and every use of `farm.toolchains`/`FarmToolchainsKey`, to check the key-name and gate-farm rules.

I created no throwaway repositories.
