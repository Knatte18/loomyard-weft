# Hub account letters mapped per machine; every launch on a numbered login

A hub's board is shared by every machine of the hub, while Claude account numbers differ per machine.
So the board and `beam.yaml` now name an account by a letter of the hub, and each machine maps a letter to its own account number.
Every Claude session lym launches now runs on a registered numbered account; none runs on the machine's own login in `~/.claude`.

## What changes

- **Letters and the map.**
  `claude.account_letters` lists the hub's letters, single upper-case letters, in the hub's default layer.
  A hub worktree's own `claude.yaml` that sets it is refused at load.
  It is unset by default: then no letter is refused as unlisted, and the hub's letters are every letter whose number this machine registers.
  `claude.account_numbers` is a machine key mapping a letter to this machine's account number; two letters may share a number,
  and a letter it leaves out maps to its position in the alphabet, `A` to 1, so existing accounts 1 and 2 become `A` and `B` with no machine file write.
  A list entry or map entry of no valid form is refused at load.
- **One form in every validator.**
  `beamsetting.ReadAccount` classifies a value: `auto`, a letter, a legacy number from 1 to 26, a number above 26, or no form.
  `beam.account` (dobbyengine), a board entry's `account` (boardengine and boardcli) and the engine's own resolution (claudeengine) all read through it.
  The legacy `default` reads as `auto`, and a legacy number `n` from 1 to 26 as the `n`-th letter, which counts as listed even while the hub's list lacks it.
  A number above 26 has no letter and is refused, naming `claude.account_letters`.
  A letter written as a letter that a set list lacks is refused, naming the list and the `lym config claude --layer default --set` that adds it.
  The template default of `beam.account` becomes `auto`.
- **Every launch on a numbered account.**
  A worktree's row resolves a letter through the machine's map; its number must be registered and hold a login.
  `auto` picks among the logged-in registered accounts the hub's letters map to.
  An engine told no worktree resolves `auto` over every registered number.
  The launch always exports the account's directory as `CLAUDE_CONFIG_DIR`, unsetting it only for a directory that resolves to `~/.claude`.
  With no logged-in registered account a launch is refused, naming `lym claude account register` and `lym claude login`;
  a letter whose number is unregistered or holds no login is refused naming those verbs and `claude.account_numbers`.
- **Pick record.**
  A worktree's row holds its value (`auto` or a letter) and the letter and number it runs under.
  `shuttleengine.HeldAccount` carries them as `Pick`, a new `shuttleengine.AccountPick{Letter, Number}`.
  A row an older build wrote, naming `default`, a number as its value or no letter, reads as no row and is resolved afresh at the next launch.
  The usage-limit switch picks among the accounts the hub's letters map to and writes the new letter into the row.
- **Account capability.**
  `AccountKeeper.CheckAccountNumber` becomes `CheckAccountValue(value, requireRegistered)`.
  New are `ResolveAccount`, a setting value to its letter and number, and `HubLetters`, the hub's letters and whether the hub lists them.
  `RegisteredAccount` gains `Letters`, the hub letters that map to the number.
- **Board writes.**
  A board entry's account written as an unlisted letter is refused on every machine;
  a value whose number this machine does not register is refused only where this machine owns the entry, as before.
  `lym board list --text` shows a task's row as `runs on <letter> (number <n>)`.
- **List writes.**
  A hub-wide write of `claude.account_letters` is refused while the list lacks a letter that a board entry's `account`,
  the prime's own `beam.yaml` or a beam's own `beam.yaml` on this machine names, and the refusal names each such place.
  `hubgeom.HubConfigChecks` declares that check by module, and `configcli` runs it beside the module's loader on every hub-wide write,
  refusing only a failure the write newly causes, as the loader check does.
- **`lym claude login` and `run`** take a letter, resolved through the machine's map, or an account number.
  Given no account, the chooser lists each registered number with the hub letters that map to it, and reads a letter or a number.
- **Docs.**
  The glossary's **account** line, `docs/reference/claude-accounts.md` and the package docs of the touched packages describe letters, the map and the numbered launch.

## Design decisions

- The letter-list write check lives in `hubgeom` and runs from `configcli`, outside the packages first planned,
  since only a package that knows the hub's geometry can read the board and each beam's `beam.yaml`,
  and `configreg` and `shuttleengines` sit below `hubgeom`.
  Its comparison is a pure function, so it is tested without a hub.
- An unlisted letter set in a `beam.yaml` through `lym config beam --set` is not refused at that write, since `dobbyengine` reads no `claude.yaml`;
  it is refused at the next resolution of that worktree's account, at worktree creation or launch, naming the list.
- `login` and `run` keep taking a number besides a letter, since each account's desktop launcher runs `lym claude login <n>`.
  A number given to them names the account itself, never a legacy letter.
- The template default moves from `default` to `auto` with no reinterpretation: a hub file still holding `default` reads as `auto`.
- A held fixed row is re-resolved from its letter at every launch, so a changed machine map moves the worktree to the newly mapped number.
- `battencli` needs no change: the creation pick writes the pick record through `PickAccount`.
- The walk that renames stored `default` and numbers to letters is not part of this change; legacy values keep loading until it runs.

## To check by hand

- Launches told no worktree, such as tests across the repository that build a Claude launch line, now need a registered, logged-in account.
  The engine's own tests point the registry and home at temporary directories;
  a test elsewhere that builds a launch through `shuttleengines` reads the real per-user registry, so on a machine with no logged-in account it is refused.
- Set `claude.account_letters` on a hub with a board entry naming a letter the new list lacks, and confirm the write is refused and the file is put back.

## Merge danger

**Door:** one-way
**Blast radius:** accounts

The door is one-way: account rows now carry a letter, and once board entries or `beam.yaml` files name letters, an older build refuses them,
so a revert of this commit leaves values behind that the reverted build cannot read.
The radius is the account machinery: every Claude launch now resolves a registered numbered account and is refused without one,
which reaches every role lym starts, the board's account checks, and hub-wide writes of `claude.yaml`.
