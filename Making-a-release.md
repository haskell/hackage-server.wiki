This page describes how to make a release of the Hackage server and how to update the instance running on http://hackage.haskell.org/.

lease of the Hackage server and how to update the instance running on http://hackage.haskell.org/.

## Notes on the server setup

 * Note: **You must be part of the `hackage` and `hackage-build` groups.** Ask Austin, Duncan or Herbert about this (or email <admin@haskell.org>.)

`hackage.haskell.org` is a Debian 7 machine. The server instance is predominately located in `/srv/hackage`. It's proxied by `nginx` on the frontend. Here's the directory overview:

```
/srv/hackage
 |
 \-- bin/ # A set of bash scripts, which conveniently start the server binaries in lib/ with pre-configured arguments. 
          # bin/ itself is a symlink to /srv/hackage/git/private/bin
 |
 \-- git/ # Hackage server source code, extra scripts
     |
     \-- private/ # Some private scripts facilitating deployment
     |
     \-- public/ # The public source code from http://github.com/haskell/hackage-server
 |
 \-- lib/ # Library directory, containing the raw binary executables
 |
 \-- log/ # Server, builder, and mirror log files
 |
 \-- var/ # State for the hackage server, builder, and mirror

/srv/etc.d/
 |
 \-- hackage-server # Init script for hackage-server process
 |
 \-- hackage-mirror # Init script for hackage-mirror process
 |
 \-- hackage-builder # Init script for hackage-builder process

```

The init scripts automatically run `/srv/hackage/bin/hackage-{mirror,server,builder}` for you, so there's no special configuration needed.

## Building the release

TODO

## Starting a testing instance for http://beta.hackage.haskell.org.

## Building the release

TODO

## Testing

TODO

### Starting a testing instance

To run on http://beta.hackage.haskell.org.

```
hackage-server run \
  --port=8082 \
  --ip=127.0.0.1 \
  --base-uri=http://hackage.haskell.org:82 \
  --state-dir=/home/hvr/tmp/state/ \
  --static-dir=/srv/hackage/var/server/datafiles \
  -v \
  --tmp-dir=/home/hvr/tmp/state/tmp
```

## Uploading the package to Hackage

TODO

### Tagging the release in Git

TODO

## Updating the official instance
e package to Hackage

TODO

### Tagging the release in Git

TODO

## Updating the official instance

Once you're part of the `hackage-build` and `hackage` groups on the server, you can control the init scripts:

```
$ /etc/init.d/hackage-server
$ /etc/init.d/hackage-builder
$ /etc/init.d/hackage-mirror
```

These work as expected on Debian. Next, you can find the server directory layout here: `/srv/hackage/git`. There are two directories, one public and one private. The public directory contains the source code. The private one contains the binaries.

Build the hackage server:

```
$ cd /srv/hackage/git/public
$ cabal build
```

Now you can use the `install.sh` script to copy everything:

```
$ ../private/scripts/install.sh
```

This will:

 * Stop `hackage-mirror` and `hackage-build`. Then, stop the `hackage-server` afterwords
 * Copy over the new binaries to `/srv/hackage/lib`.
 * Restart `hackage-server`
 * Restart `hackage-mirror` and `hackage-build`

Which should perform a full upgrade.
