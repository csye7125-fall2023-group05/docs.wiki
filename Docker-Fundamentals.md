# Docker

Docker is a platform that enables developers to automate the deployment of applications inside lightweight, portable containers. Containers are a form of virtualization that allows applications and their dependencies to be packaged together in a consistent and reproducible way. Docker provides a standardized way to package, distribute, and run software in containers.

## Features

Key features of Docker include:

- ***Containerization:*** Docker uses container technology to encapsulate applications and their dependencies. Containers are isolated from each other and from the underlying system, ensuring consistency across different environments.
- ***Portability:*** Docker containers can run on any system that supports Docker, whether it's a developer's laptop, a test environment, or a production server. This portability eliminates the "it works on my machine" problem, making it easier to move applications between different environments.
- ***Versioning and Image Registry:*** Docker uses images, which are lightweight, standalone, and executable packages that include everything needed to run a piece of software, including the code, runtime, libraries, and system tools. These images can be versioned and stored in a registry, making it easy to share and distribute applications.
- ***Dockerfile:*** Docker images are created using a script called a Dockerfile. The Dockerfile contains instructions for building the image, specifying the base image, adding dependencies, and configuring the environment.
- ***Orchestration:*** Docker can be used in conjunction with orchestration tools like `Docker Compose` and `Kubernetes` to manage the deployment, scaling, and networking of containerized applications in a clustered environment.
- ***Resource Efficiency:*** Containers share the host system's kernel and do not require a full operating system, resulting in efficient resource utilization and faster startup times compared to traditional virtual machines.

## Installation

To use docker, we need to have the `Docker desktop` installed on our machines. We can do this by visiting [https://www.docker.com/products/docker-desktop/](https://www.docker.com/products/docker-desktop/) to install the latest version of the software from the official source.

## Working with Docker

To *dockerize* an application, we need to create a `Dockerfile` that will help the docker service to understand and containerize our application.
Docker can build images automatically by reading the instructions from a Dockerfile. A Dockerfile is a text document that contains all the commands a user could call on the command line to assemble an image. This page describes the commands you can use in a Dockerfile.

Here is an example of a `Dockerfile` that will create a docker image of an application:

```Dockerfile
# which node to use for your container
FROM node:lts-alpine

# the directory where the appication will be copied to in your container
WORKDIR /usr/src/app

# copy the files required that define the application dependencies to the container WORKDIR
COPY package*.json ./

# commands to run to install dependencies
RUN npm install

# copy remaining contents of the base(app) directory to the container WORKDIR
COPY . .

# port that must be exposed to the client where the application is running in the container
# NOTE: we will need to use the -p flag when running a container with this image to expose ports
EXPOSE 3000

# command to start the application in the container
CMD ["yarn", "start"]
```

To ignore files to be copied into the container `WORKDIR`, we can use a special file called `.dockerignore`, which will ignore those files when using the `COPY` command in the Dockerfile during a build.

Example:

```ignore
# https://docs.docker.com/build/building/context/#dockerignore-files/
.env
node_modules/
*.log
logs/
k8s/
```

> For more information on the instructions supported for Dockerfiles, [refer the original documentation](https://docs.docker.com/engine/reference/builder/).

The Dockerfile will build a docker image with a `DIGEST` and `OS/ARCH` (the architecture of your workstation). In order to build images for other hardware architectures, use [`Docker buildx`](https://github.com/docker/buildx) ([see below](#multi-platform-builds)).

### Building images & running containers

- To create a simple docker image, we can use the `docker build` command:

  ```shell
  # -t option to tag the image with a version
  # if a version is not provided, the default tag is 'latest'
  # the '.' option at the end is to build the current working directory
  docker build -t <image-name>:<image-version> -f <optional-dockerfile-name> .
  ```

  Example:

  ```shell
  docker build -t api:v2 -f Dockerfile.dev .
  ```

- To verify your image is built and ready:

  ```shell
  # lists all images that docker has built or pulled from docker hub
  docker image ls -a
  ```

- To create and run a container:

  ```shell
  # -ti is to run the container in an interactive terminal mode
  # --name is to name your container
  # -p is to expose the port from the container to the local machine where the container is running
  docker run -ti --name <container-name> \
  -p <local-machine-port>:<container-port> \
  <image-name>:<image-version>
  ```

- To stop a running container:

  ```shell
  docker container stop <container-name>
  ```

- To restart a stopped container:

  ```shell
  docker container start <container-name>
  ```

- A few things to remember when building docker images:
  - The digest remains the same if image is same `(immutable)`
  - Tags are not immutable `(mutable)`
  - After running in detached mode we can use docker logs to observe the logs
  - Containers are `immutable` (View Only)
  - When re-building a docker image, the cache from the previous build are used. Hence it is important to pay attention to how you define the steps for your build in the `Dockerfile`
  - `--no-cache` to ignore the cache to build an image

### Debugging containers

To debug containers must have a **Shell** access. We can then access the container using the following command:

```bash
docker exec -ti <container-id> /bin/bash
# OR
docker exec -ti <container-name> /bin/sh
```

Once inside the container, we have access to all resources within the container. We mostly use this in order to check logs and resolve errors in case there are any.

> We can refer to the container we need to SSH into using the container name or the container id, either work. Same goes for the default shell we want to use after we ssh into the container. We can use `bash` or `sh`.

We can also use the `docker logs` command to get the logs for a currently running container:

```shell
docker logs <container-id>
docker logs -f <container-id>
```

### Bind Mounts

The `-v` flag represents the volume in our container, where our application will be uploaded in the Docker image.

```shell
docker run --name <container-name> \
-p <local-machine-port>:<container-port> \
-v <local-machine-dir>:<container-WORKDIR-PATH> \
<image-name>:<image-version>
```

Example:

```shell
docker run --name rest-api-container-2 \
-p 3000:1337 \
-v $(pwd):/usr/src/app \
api:v1
```

> NOTE: If you are on a windows computer, `$(pwd)` will not work. Instead, use `%cd%`.

## Anonymous Volume

To leave the `node_modules` directory (and other such directories in your application) untouched in the local machine directory, and to not track it in the docker container, we use anonymous volumes.

```shell
docker run --name <container-name> \
-p <local-machine-port>:<container-port> \
-v <local-machine-dir>:<container-WORKDIR-PATH> \
-v <container-WORKDIR/node_modules> \
<image-name>:<image-version>
```

Example:

```shell
docker run --name rest-api-container-3
-p 3000:1337 \
-v $(pwd):/usr/src/app \
-v /usr/src/app/node_modules \
api:v1
```

Since we do not have the `:` colon to link this volume in our container to the local machine directory, this is an anonymous volume.

## Stats & Resource Limits

- To check the stats of a running container:

  ```shell
  docker stats <container-id>
  ```

- If at container launch time, we want to restrict the resources a container uses (by default all use the same resources), we can use resource constraints on memory and cpu:

  ```shell
  # `b`,`k`,`m`,`g` indicate bytes, kilobytes, megabytes or gigabytes
  # 1 cpu = 1000m
  # `-m` flag (memory) to limit the resources during running a container
  docker run --cpus="0.1" -m="8m"
  ```

## Multi-Platform Builds

Create a new builder instance, [reference](https://docs.docker.com/engine/reference/commandline/buildx_create/).

```shell
docker buildx create --name=custom_builder --use
docker buildx ls
# If you want to push the image then while building image add --push flag
docker buildx build --platform=linux/amd64,linux/arm64 -f Dockerfile.app --no-cache -t sydrawat01/api:latest -t sydrawat01/api:0.0.2 .
```
