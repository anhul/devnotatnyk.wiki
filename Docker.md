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
Kill the container using its id.
```
$ docker ps
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS              PORTS                  NAMES
392e1f597bbe        tutum/hello-world   "/bin/sh -c 'php-fpm…"   4 minutes ago       Up 4 minutes        0.0.0.0:3000->80/tcp   recursing_joliot
$ docker kill 392e1f597bbe
392e1f597bbe

```

## References
1. [How To Install and Use Docker on Ubuntu 18.04](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-18-04)
2. [Introduction to Microservices, Docker, and Kubernetes](https://www.youtube.com/watch?v=1xo-0gCVhTU)
3. [Docker default and custome bridge network](https://www.youtube.com/watch?v=Tx12haz-4VA)
4. [How to move docker's default /var/lib/docker to another directory on Ubuntu/Debian Linux](https://linuxconfig.org/how-to-move-docker-s-default-var-lib-docker-to-another-directory-on-ubuntu-debian-linux)