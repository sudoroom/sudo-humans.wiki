This page has some collected information about how the app runs in production. Obviously since this is a public wiki, don't put anything here that should remain private.

# Environment
We are running on Debian jessie.

There is an init script at `/etc/init.d/sudo-humans`, which starts the app using [psy](https://github.com/substack/psy).

## Privilege Separation
_At the moment, this section is aspirational. This note will be removed when the changes implementing privilege separation have gone live._

The app runs as user `sudohumans` and listens locally on port 5000. It doesn't need to write to many file system locations, so the source code of the running app is owned by a separate user, `sudohumans-src`, and is only writable by that user. Most of the source tree can be world-readable. The notable exception to this is `settings.js`, which contains a private Stripe API key. To prevent exposure of the private API key, the permissions of `settings.js` need to be `0640` with owner `sudohumans-src` and group `sudohumans`.

# Deploying code changes
WIP