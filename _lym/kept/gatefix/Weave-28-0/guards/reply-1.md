# Guard gate fix — no code failure to fix

The report names no failing guard or test.
The verify run discovered 0 tests in tier0, with 0 failed, and then stopped on an infrastructure refusal:

> the farm on septim takes no run of this hub: the farm runs lym build 640e73fa36fb and this hub's is build f0f8dc96c44b, and this machine holds no verified release

Running `lym gate test --gate darn-guards` again returned the same refusal and ran no test.

## Left

- **The farm peer refuses tier0 because of a build mismatch.**
  This is not a fault in the repository's code, so no commit is made.
  To clear it, the operator brings septim's farm to this hub's build.
  The way forward in the refusal names two routes: a run of the peer setup script that `lym peer start` writes on septim, from a shell outside any lym session, or a signed release that reaches the farm machine.
  The other option is to let the hub's gate runs stay on this machine.
  Then the guards need to run again.

The worktree is unchanged and clean.
