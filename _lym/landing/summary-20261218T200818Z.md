# Report the rerun of the tenter trial's step 3 on cs and sbone

Adds `docs/research/trial-step3-rerun-cs-sbone.md`, lists it in the research index,
and notes the rerun in the third sandbox trial's outcome. No code changes.

Step 3 is still red on both `cs` and `sbone`.
With tenter v0.13.0 and the approved, shipped agent policy, every tented start is refused:
the write probe in `internal/tenting` reports the git shim root as writable,
although the write lands in tenter's private home and never reaches the host.
The tented drift capture, `dotnet test` and commit are therefore still not shown, and no repeat run was made.
`shuttle.tenting` is off on `lyt`, `cs` and `sbone`.

Not run: any start on `lyt`, and a fix of the probe.

## Merge danger

**Door:** two-way
**Blast radius:** docs
