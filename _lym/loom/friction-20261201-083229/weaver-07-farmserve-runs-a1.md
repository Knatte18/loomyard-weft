# Implementing card 7, farmserve-runs

An earlier batch's `TestRunnerMode/.../TheProcessCap` failed the memory guard intermittently, and then reproducibly under `-count 10` on its own.
Its 1100 `sleep` processes held 5.8 to 8 GB unless the process cap killed them between two memory samples.
It first showed as a memory kill that named my new tests among the unfinished ones, so it took several runs to place.

The card gate runs no guard step and `TestFslinkOnly_NoRawLinkCalls` is landing-only,
so a raw `os.Symlink` passed the card gate and was found only by running `./cmd/lym` at tier0 by hand.
