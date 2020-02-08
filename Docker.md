## Installation
See reference 1.
## Basic commands
To view all available subcommands, type:
```
$ docker
```
Run simple docker container.
```
$ docker run hello-world
```
Print containers.
```
$ docker ps
```
Run docker simple container `tutum/hello-world` which lunch web-server on port 80. Bind port 3000 of localhost to port 80 of the container. Use option `-d` to run in detached mode.
```
docker run -p 3000:80 tutum/hello-world
docker run -d -p 3000:80 tutum/hello-world
```

## References
1. [How To Install and Use Docker on Ubuntu 18.04](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-18-04)