To get up and running with the system as fast as possible, we use [docker](http://docker.com/).

## Running the app
```bash

docker run --rm --name little-sister-local  -p 80:80 -p 443:443 jolocom/little-sister
```

## Development
```
# TODO

```

## Image development
```bash
# Build the image
cd $REPO_ROOT
docker build -t jolocom/little-sister .

# push the image to dockerhub (ask @reederz for access)
docker push jolocom/little-sister
```