```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to a goal point of the decision record and report any change or goal point left without a match.

**Decisions** (the record has no plan and no `Added after Discussion` entries, so the decisions are the goal points under `## Goal`):
- **G1:** pass the module name into configcli's hub-write guard from the callers of `configDirs.refuseHubWrite`.
- **G2:** refuse the creel module when the write passes only through the sandbox permit.

**Per change:**
- **C1** traces to **G1**. The guard takes the module: the `hubWriteGuard` field type, `refuseHubWrite(out, module)`, `realHubWriteGuard` and the `dispatch` parameter and doc (`internal/configcli/hubwide.go:53-56,138-153`, `configcli.go:529-535,885-891`).
- **C2** traces to **G1**. `editOne` and `setModule` pass their module on the default and machine layers (`configcli.go:149,154,271,276`).
- **C3** traces to **G1**. `applyPreset` checks the guard once per preset module, before any write (`preset.go:107-111`). Moving the call into the loop is the edit that passing a module there forces.
- **C4** is forced by the signature change in C1. Reconcile wraps the guard as `guard("")` (`reconcile.go:51-54`). Its trace to G2 is under the finding below.
- **C5** traces to **G2**. `hubWriteRefusal` takes `module` and refuses `creel` after the sandbox permit passes, and its doc comment says so (`hubwide.go:65-91`).
- **C6** is forced by C5. `creelconfig` exports `Module` and `TrustedHubsKey` so the refusal names the module and keys from constants, as PATTERN-config-key-names requires (`internal/creelconfig/config.go` diff).
- **C7** is forced by C5. Docs that state the grant now name the exception: `docs/overview.md:1164`, `internal/configcli/doc.go:41`, the `sandboxhub.go` package doc, and the `SandboxHubs` field comment in `creelconfig/config.go`.
- **C8** is forced by C1 to C5. In `configcli_test.go` the guard fixtures changed signature, the shared `taskSessionGuard` helper was added, and a new creel refusal row was added. In `preset_test.go` the guard changed signature and a new row checks that a refusal of a later module writes nothing.

**Per decision:**
- **G1** is built by C1, C2 and C3. C4 is a caller that passes an empty module rather than a name.
- **G2** is built by C5, with the docs in C7. The one exception is reconcile with `--layer default`; see the finding.

No change traces to nothing. The commit carries no `Pattern-Departure:` trailer.

**Finding**
- **Severity:** LOW
- **Class:** scope
- **Location:** `internal/configcli/reconcile.go:51-54`, with the exemption stated at `internal/configcli/hubwide.go:72-73`
- **Summary:** `lym config reconcile --layer default --apply` from a run allowed only by the sandbox permit still writes the sandbox's `creel.yaml`, against the literal wording of G2.
- **Evidence:**
  - The reconcile passes `guard("")`, and `hubWriteRefusal` refuses only when `module == creelconfig.Module` (`hubwide.go:88`).
  - `reconcileDefaultLayer` then rewrites every registered module's board file, creel included, through `configsync.ReconcileHubWideAt` with `PruneUnknown: true` and `SeedDefaults: true` (`hubwide.go:274,305`; `configsync.go:520-539`).
  - G2 says to refuse the creel module "when the write passes only through the sandbox permit", and no Rulings or `Added after Discussion` entry licenses an exemption for reconcile.
- **Mitigation:** creel is registered with no `OpenMaps` and no `SeedsFromPrime` (`configreg.go:163`). No move table targets creel. So the reconcile can only prune unknown keys or write the header-only base, and it cannot add a hub to either list. That is why the severity is LOW rather than higher.
- **Fix:** either pass `creelconfig.Module` into the guard for an apply that would change `creel.yaml`, or keep the exemption and have the parent record it.

Tool calls: none. I created no throwaway repositories.
