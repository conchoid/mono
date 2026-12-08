# Docker Images for mono

This repository contains Dockerfiles to install mono within docker containers. Pre-build images are available at [Docker Hub](https://hub.docker.com/repository/docker/conchoid/mono/).

Build and push the `6.12.0-trixie` image for Linux amd64 and arm64 with Docker Buildx:

```sh
docker buildx build --platform linux/amd64,linux/arm64 \
  --tag conchoid/mono:v6.12.0-4-trixie \
  --push 6.12.0-trixie
```
