Fixed `TestStrandIdentityRecords`, which failed with `invalid reed.debug_log ""`.

`AddStrand` booted a tmux session, and the test engine's config leaves `reed.debug_log` empty.
The test now adds its hidden strand through `addStrandLocked` under `withOpLock` and saves the state.
Every assertion is unchanged.

`lym gate test ./internal/reedengine --gate darn-write` passed afterwards: 1196 passed, 0 failed.
Nothing left unfixed, and no unrelated failures seen.
