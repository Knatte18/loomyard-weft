---
round: 2
focus:
  - "internal/machinesetup/probe.go, RunProbe: does the whole call return within a stated bound when the probed program, or a descendant that inherited its stdout, outlives the timeout or the direct child's exit? Check what a probe reports when that bound is what ends it."
  - "The rustfmt entry of the rust row in internal/langtable/languages.yaml, probed by RunProbe in internal/machinesetup/probe.go through rustup's proxy: can running the verb from a directory holding a rust-toolchain.toml install or write anything beyond the token cache and the registry seed? Where the answer rests on rustup behaviour, say whether it was verified."
  - "If the machine table or the probe runner's signature gained a probe environment (internal/langtable/machine.go, internal/langtable/languages.yaml, internal/machinesetup/probe.go and items.go): check the parse refusals, that every caller passes the right environment, that the shipped-table pin and the docs agree with it, and that it matches the answer key."
  - "internal/machinesetup/items.go, tokenItem and accountItems: for each error githubclient.CheckToken and the account registry read can return, including the refusal inside a tent, does the item's state, detail and fix give the way forward the error's owner names, and no contradicting one? Check that the tests in internal/machinesetup/report_test.go say what they assert."
---

The entries cover the probe runner, what a probe may write, and the refusals the report carries.
