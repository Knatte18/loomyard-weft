# Retire the login-replaced death cause and the ahead-of-expiry restarts of confined sessions

`tent-login-replaced-death-retire` · Task · enhancement, shuttle, claude, shed

Depends on: [`tent-login-outside-session`](design-tent-login-outside-session.md), [`orch-reserve-by-time-left`](design-orch-reserve-by-time-left.md)

Since tent-login-outside-session, a confined Claude session runs on a config dir with a stand-in login, and tenter reads the real login at each request.
The shipped agent policy no longer holds any login file read-only, and lym refuses a policy that declares account_dir without login_file.
So tenter never ends a session over a renewed login, and these paths are left with nothing to act on:

- shuttleengine: DeathCauseLoginReplaced, ErrAgentDiedOnLoginReplaced, LoginFileReader and Run.endedOnLoginReplaced (loginreplaced.go), and tenting.EndedOnReplacedPath for the login file.
- shedadapters: the wraps of ErrAgentDiedOnLoginReplaced in bouncerdied.go and multillm.go.
- loginrestart.go: restartAheadOfLoginExpiry restarts a session ahead of the expiry of the token it holds; a confined session holds a stand-in a year ahead, so it never acts. The renewal ahead of expiry of the real login is the dobby's RenewDueLogins.

Remove them, or keep restartAfterLoginFailure alone, which still renews a lapsed real login from outside the tent.