This page describes how to make a release of the Hackage server and how to update the instance running on http://hackage.haskell.org/.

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

TODO
