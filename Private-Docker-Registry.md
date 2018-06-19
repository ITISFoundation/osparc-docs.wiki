# Delete images
This seems to be more complicated than anticipated. The following recipe allows to delete all tags from a given image

```
# check github repo for other options below, this command removes all simcore/dag
docker run --rm anoxis/registry-cli -l user:password -r https://masu.speag.com -i simcore/dag --delete-all
# now stop the registry
docker-compose stop
# run the garbage collector
docker-compose run --rm registry bin/registry garbage-collect /etc/docker/registry/config.yml
# physically remove the images
rm -rf data/docker/registry/v2/repositories/simcore/dag
# restart registry
docker-compose up -d
```