```yaml
lens: fix-proposal
outcome: reported
```

Task: I checked whether the reviewer's proposals for F2 and F3, as carried out, are wrong or break anything.

no findings

- **F2:** Moving `InstallReplay` into the three subtests changes no assertion. Each subtest still installs before its first reconcile, and the steps now ahead of the install only copy the hub and add pairs, with no origin movement that would need a replay. The registration is process-global, so a parallel test can still have installed it before the template builds. The old code allowed that too, and the fix does not make it worse.
- **F3:** `filepath.Rel` from the resolved template root works for all three paths, since each is joined from that root. The clone still receives the forward-slash origin URL, and its destination is the same directory, now given as an absolute path. A failed template build still leaves `template.root` empty, so the guard fires before `template.fixture` is read. `buildOwnerFixture` had a single caller.

No further tool calls, and no throwaway repositories.
