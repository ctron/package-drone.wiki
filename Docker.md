It is now possible to run Package Drone inside a docker container.

There is an instance available on Docker Hub: https://registry.hub.docker.com/u/ctron/package-drone/

# Starting docker instance

```
docker run -p 8080:8080 -a stdin -a stdout -a stderr -i -t ctron/package-drone:latest
```

# Database

The docker container *does not* contain a database instance. So you will need to set up one on another machine and configure the Package Drone instance in the docker container to use it.

Even if the MySQL server is running on the same machine that the docker instance is running you cannot use "localhost" as hostname. The docker instance cannot connect to "localhost" and access the database on your local machine from inside a docker container. That is what docker is for!

You will need to access the MySQL instance using your machines external IP address (ethernet port, not dialup!).

For this you will also need to configure the MySQL user not to use "localhost". See https://github.com/ctron/package-drone/wiki/Setup#create-a-new-user

# About

The instance is based on Ubuntu 14.10 with OpenJDK 8.