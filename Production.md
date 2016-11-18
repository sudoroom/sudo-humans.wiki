This page has some collected information about how the app runs in production. Obviously since this is a public wiki, don't put anything here that should remain private.

# Environment
We are running on Debian jessie.
The app runs as user `sudohumans` and listens locally on port 5000.

There is an init script at `/etc/init.d/sudo-humans`, which starts the app using something called `psy`.

# Deploying code changes
...?