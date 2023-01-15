# **Docker**

## **Docker Essential Commands**

Determine docker version
```docker
docker version
```

Run a container using an image (attached mode)
```Docker
docker run centos
```

Run container in background (deteched mode), returning prompt control instead of docker container's stdout
```docker
docker run -d centos sleep 20
```

Pull an image from the docker library repository

```Docker
docker pull centos
```

Note: Docker is used to run services and applications. Running an OS is will immediately shutdown since the OS image is just a base image which is used as a base OS for web applications, services, servers etc. that depend on the OS

You need to execute a service or application on the base image OS to keep it alive.

The following will prompt into the centos OS terminal input and execute bash, returning the bash prompt since it is running in the foreground

```docker
docker run -it centos bash
```

Run in background, returning prompt control instead of docker container's stdout
```docker
docker run -d centos sleep 20
```

If you wish to execute commands in the container hosting the image:
```docker
# docker exec {container name OR id} {command name}
docker exec e7a cat /etc/*release*
```

Pull an image from your own repo

```docker
docker pull username/image-name
```

Show all running containers

```docker
docker ps
```

Show all containers, including ones that exited
```docker
docker ps -a
```

Stop running container
```docker
docker stop {container name OR container id}
```

Remove docker container
```docker
docker rm {container name OR container id}
```

Can remove multiple containers in one command
```docker
docker rm 345 e0a 773
```

List images that are currently pulled
```docker
docker images
```

Remove images

**NOTE:** images that have dependent containers cannot be removed without removing dependent containers first
```docker
# docker rmi {image repo name OR image id}
docker rmi busybox
```

## **Docker Run Advanced Commands**

Append command to docker run
```docker
docker run ubuntu cat /etc/*release*
```

Run a specific version of an image's version using the `TAG`
```docker
docker run ubuntu:17.10
```

Run container in detached mode to run it in background and return to docker prompt
```docker
docker run -d ubuntu sleep 1500
```

Attach to running docker container
```docker
# docker attach {image name OR id}
docker attach fe12
```

## **Docker Port Mapping**

To access the container's running service (say a web application), you have to map a an external port which the docker host will listen to and map that external port to the internal port of the running service (running image)


```docker
# docker run -p {external port}:{internal port} {image name OR id}
docker run -p 50:8080 jenkins/jenkins
``` 


## Build image locally

[docker build command](https://docs.docker.com/engine/reference/commandline/build/)

```powershell
docker build -f .\DeploymentTool\Dockerfile -t deptool1 .
```
## Deploy Image into Container

[docker create container and run image](https://docs.docker.com/language/nodejs/run-containers/)

```powershell
docker run -d -p 49152:80 deptool1
```