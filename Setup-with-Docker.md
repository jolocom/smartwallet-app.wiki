To get up and running with the system as fast as possible, we use [docker](http://docker.com/).

## Setting up
```bash
# Run the 
docker run jolocom/little-sister

```

## Image development
```bash
# Build the image
cd $REPO_ROOT
docker build -t jolocom/little-sister .

# push the image to dockerhub (ask @reederz for access)
docker push jolocom/little-sister
```