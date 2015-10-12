Install [Docker](https://www.docker.com/). Checkout the repository and run `sh install/docker/deploy.sh`. The service is looking automatically for a MongoDB Container named "probr_mongodb_1" (see: [probr-core](https://github.com/probr/probr-core)). It currently won't launch unless this container is running.

## Docker
To check whether the service is up and running run `docker ps`.

## Deploy
Simply use `sh install/docker/deploy.sh` from the probr-analysis directory to automatically pull, build and restart the container.

## MongoDB
To connect to the local mongodb, execute the following command:

`mongo --host $(docker inspect --format '{{ .NetworkSettings.IPAddress }}' probr_mongodb_1)`

This makes sure you always have the correct IP-address.