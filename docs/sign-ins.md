# Spotify sign-ins

**You never enter a Spotify password.** This package deliberately offers no
username/password option, because passing credentials on a command line makes them
readable by every local user through `ps`.

Instead, Spotify issues a reusable, device-specific token the first time you play to a
speaker. SpotConnect stores that token, and from then on the speaker registers itself
with Spotify's servers whenever the package starts. That is what keeps it in your device
list when no Spotify app is nearby, and what makes it reachable from outside your network
or from home automation. Without stored tokens the speaker only appears while a Spotify
app discovers it locally.

Storing tokens is on by default; the install wizard's **Keep my speakers signed in** and
`SPOTCONNECT_CREDENTIALS_ENABLED` in [Configuration](configuration.md#shared) switch it.

## Where the tokens are kept

The tokens are written to a package-private directory with mode `0700`, owned by the
unprivileged `spotconnect` user the daemons run as. Upstream writes each file `0600`
([SpotConnect#76](https://github.com/philippe44/SpotConnect/issues/76)); the directory is
a second layer, and the reason its location is fixed rather than configurable — a
configurable path invites pointing it at a shared folder, which is the one place they
must never be.

## Sign in again

After switching Spotify accounts, or if a speaker stops responding, discard the stored
token and let a fresh one be issued:

- **From the GUI:** on the next package update, tick **Forget stored Spotify sign-ins**
  in the upgrade wizard. The step is skipped entirely when nothing is stored.
- **By reinstalling:** uninstalling deletes the tokens.
- **Over SSH:** `sudo rm /var/packages/SpotConnect/target/credentials/*.json`, then
  restart the package.

Afterwards, play to each speaker once and it is signed in again.
