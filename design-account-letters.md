# A hub names Claude accounts by letter, each machine maps a letter to a number, and every launch runs on a registered numbered account

`account-letters` · Task · feature, claude, config, dobby, board, batten, shuttle, heddle · draft

Decision record: [Sketch](decision-account-letters.md)

Depends on: [`account-registry`](design-account-registry.md), [`board-project-members`](design-board-project-members.md)

Filed from the Sketch `claude-accounts-design`.

Takes: account-registry's registry methods and login verbs
Delivers: D3 whole: claude.account_letters, refused in the worktree layer, claude.account_numbers as a Machine key, the positional default, the hub's letters while no list is set, the refusal of an unlisted letter and of a list write that drops a letter a board entry or beam.yaml names, the launch refusal naming register, login and the map key, and the glossary's account line. D4's letter form: login and run take a letter, and the chooser shows the letters this hub maps to each number. D1's steps but the walk: beam.account and an entry's account field take auto or a letter in every validator (beamsetting, dobbyengine, boardengine, boardcli, claudeengine), the template default becomes auto, every launch, an engine told no worktree included, runs on a registered number with its directory exported, a launch with no logged-in account is refused, and default, a legacy number 1 to 26 and a number above 26 read as D1 states. The worktree row's pick record holds the letter and number it took
Exports: the capability's letter resolution: a setting value to its letter and number, the hub's letters, and the row's pick record {letter, number}, which account-task-account renders on the board and account-pick-admission writes per launch

The part changes these packages:

- internal/shuttleengine/claudeengine (about 600 changed lines)
- internal/beamsetting (about 40 changed lines)
- internal/dobbyengine (about 80 changed lines)
- internal/boardengine (about 80 changed lines)
- internal/boardcli (about 120 changed lines)
- internal/battencli (about 60 changed lines)
- internal/claudecli (about 80 changed lines)
- internal/shuttleengine (about 50 changed lines)
- internal/heddleengine (about 2 changed lines)
