It is now possible to run Package Drone inside a docker container.

There is an instance available on Docker Hub: https://registry.hub.docker.com/u/ctron/package-drone/

# Starting docker instance

```
docker run -p 8080:8080 ctron/package-drone:latest
```

# Database

The docker container *does not* contain a database instance. So you will need to set up one on another machine and configure the Package Drone instance in the docker container to use it.

# About

The instance is based on Ubuntu 14.10 with OpenJDK 8.