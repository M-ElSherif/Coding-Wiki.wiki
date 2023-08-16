# **Docker References**

[Docker Documentation](https://docs.docker.com/)

[Docker CLI CheatSheet](https://docs.docker.com/get-started/docker_cheatsheet.pdf)

[Dockerfiles Best Practices](https://docs.docker.com/develop/develop-images/dockerfile_best-practices/)

# **Docker Essential Commands**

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

Note: Docker is used to run services and applications. Running an OS in Docker will immediately shutdown since the OS image is just a base image which is used as a base OS for web applications, services, servers etc. that depend on the OS

You need to execute a service or application on the base image OS to keep it alive.

The following will prompt into the centos OS stdin terminal (`-it`) and execute bash, returning the bash prompt since it is running in the foreground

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

Remove specific image

**NOTE:** images that have dependent containers cannot be removed without removing dependent containers first
```docker
# docker rmi {image repo name OR image id}
docker rmi busybox
```

Remove all dangling images (images not currently used)
```docker
docker image prune -a
```

Inspect a container or image
```docker
docker inpsect {container OR image}
```

Determine which base OS the container image is using

```docker
docker run python:3.6 cat /etc/*release*
```

# **Docker Run Advanced Commands**

Append command to docker run
```docker
docker run ubuntu cat /etc/*release*
```

Run a specific version of an image's version using the `[:TAG]`
```docker
# docker tag SOURCE_IMAGE[:TAG] TARGET_IMAGE[:TAG]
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
# docker run -p {external host port}:{internal container port} {image name OR id}
docker run -p 50:8080 jenkins/jenkins
``` 

## **Mapping Volume Container to Persist Data**

[Container Volumes](https://docs.docker.com/get-started/05_persisting_data/#container-volumes)

To persist data between containers you can use a volume container to map the container's data into a folder on the docker host

```docker
docker run -p 8080:8080 -v /root/my-jenkins-data:/var/jenkins_home -u root jenkins
```

# **Docker Images**

[Dockerfile Reference](https://docs.docker.com/engine/reference/builder/)

The following example explores using a docker file to build an image that will contain a Python Flask web application, with a base OS of Ubuntu

```Dockerfile
FROM ubuntu

RUN apt-get update
RUN apt-get install -y python
RUN apt-get install -y python-pip
RUN pip install flask

COPY app.py /opt/app.py

ENTRYPOINT FLASK_APP=/opt/app.py flask run --host=0.0.0.0
```

Next we build the docker image using the `dockerfile`

```docker
docker build {path of image} -t {docker account name/app name}
```

You can push the image to your repo hub

```docker
docker push moe/my-simple-webapp
```

## **Build image locally**

[docker build command](https://docs.docker.com/engine/reference/commandline/build/)

```powershell
docker build -f .\DeploymentTool\Dockerfile -t deptool1 .
```
## **Deploy Image into Container**

[docker create container and run image](https://docs.docker.com/language/nodejs/run-containers/)

```powershell
docker run -d -p 49152:80 deptool1
```

## **Environment Variables**

```docker
--env , -e		# Set environment variables
--env-file		# Read in a file of environment variables
```

Example of passing in a variable on docker run
```docker
docker run -e APP_COLOR=blue simple-webapp-color
```

## **Commands vs Entrypoint**

[Dockerfile CMD](https://docs.docker.com/engine/reference/builder/#cmd)  

[Dockerfile ENTRYPOINT](https://docs.docker.com/engine/reference/builder/#entrypoint)

`CMD` provides the image service that is run upon starting a container. 

Preferred form for the `CMD` is the json format:

```dockerfile
# CMD ["param1", "param2"]
CMD ["sleep", "5"]
```

`ENTRYPOINT` allows you to configure a container that will run as an executable. 

Preferred form is *exec* form:

```dockerfile
#ENTRYPOINT ["executable", "param1", "param2"]
ENTRYPOINT ["sleep", "2",]
```

Cmd line arguments to `docker run <image>` will be appended after all entrypoint elements in *exec* form `ENTRYPOINT`.

*exec* form will override all default `CMD` elements provided in a dockerfile.

```dockerfile
FROM ubuntu

ENTRYPOINT ["sleep"]

CMD ["5"]
```

To override the `ENTRYPOINT` using `--entrypoint` to execute something else

```docker
docker run --entrypoint sleep2.0 ubuntu-sleeper 10
```

# **Docker Compose**

**REFERENCES:**

[docker compose CLI Reference](https://docs.docker.com/engine/reference/commandline/compose/)  
[docker compose](https://docs.docker.com/compose/)
[docker compose 3 specification](https://docs.docker.com/compose/compose-file/compose-file-v3/)

Simple dockker compose YAML file:

```yaml
version: "3"
services:
  redis:
    image: redis
  db:
    image: postgres:9.4
    environment:
	  POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
  vote:
    image: voting-app
    ports:
      - 5000:80

  worker:
    image: worker-app
    
  result:
    image: result-app
    ports:
      - 5001:80
```

To create and start containers using the docker compose yaml file within the directory the command is executed in:

```docker
docker compose up
```

[CLI REFERENCE: docker compose up](https://docs.docker.com/engine/reference/commandline/compose_up/)  


# **Docker Engine**

[Docker Engine](https://docs.docker.com/engine/)  

[Docker Engine API Reference](https://docs.docker.com/engine/api/)

[Docker Engine Control Groups](https://docs.docker.com/engine/)

# **Docker Storage**

When working with Docker, it's important to understand the difference between volume mounts and bind mounts.

## **Volume Mounts:**

- A volume is a managed directory created and maintained by Docker.
- Volume mounts allow you to persist data and share it between containers or between the host and container.
- Volumes can be managed by Docker and provide additional features like easier backups, restoration, and migration.
When using volume mounts, Docker manages the location and lifecycle of the volume.
- Volumes can be named or anonymous, and they are stored in a specific location on the host system (/var/lib/docker/volumes by default).

## **Bind Mounts:**

- A bind mount is a specific path in the host filesystem mounted into the container.
With bind mounts, you explicitly specify the path on the host and the path in the container that should be connected.
- Unlike volume mounts, bind mounts are not managed by Docker and depend on the host's filesystem.
- Changes made in a bind mount will be immediately visible on both the host and the container, as they point to the same location.
- Bind mounts can be useful for development workflows or when you need direct access to host files.

Here's an example to illustrate the difference:

Using a Volume Mount:

```docker
docker run -v myvolume:/app myimage
```

- Docker creates a volume named myvolume in the managed volume directory.
- The container has a mount point at /app, which is connected to the myvolume volume.
- Docker handles the creation, management, and cleanup of the volume.

Using a Bind Mount:

```docker
docker run -v /path/on/host:/app myimage
```

- Docker mounts the /path/on/host directory on the host directly into the /app directory in the container.
- Changes made in either the host or the container will be reflected in both locations.

You can volume mount (mount storage on docker host volumes folder) or bind mount (mount storage to specified directory on docker host)

```docker
# If it's type "bind" you have to create directory on host first
docker run \ --mount type=bind,source=/data/mysql,target=/var/lib/mysql mysql

# If it's type "volume", docker storage driver create volume automatically
docker run \ --mount type=volume,source=new-vol,target=/var/lib/mysql mysql

```

# **Docker Networking**

[Docker Networking Overview](https://docs.docker.com/network/)

There are 3 main types: *host*, *none* and *bridge*


<img width="620" alt="image" src="https://user-images.githubusercontent.com/48065693/216209977-ddbbbd7a-043e-4128-bee7-17f29610b538.png">

To run a container attached to a specific network type

```docker
# docker run --network={host OR bridge OR none} {image-name or id}
docker run --network=none --name=alpine-1 alpine
```

You can use the `--network` parameter to attach to a created network

```docker
# Deploy a mysql database using the mysql:5.6 image and name it mysql-db. Attach it to the newly created network wp-mysql-network. Set the database password to use db_pass123. The environment variable to set is MYSQL_ROOT_PASSWORD.

docker run -d --env MYSQL_ROOT_PASSWORD=db_pass123 --network=wp-mysql-network  --name=mysql-db mysql:5.6

# Deploy a web application named webapp using the kodekloud/simple-webapp-mysql image. Expose the port to 38080 on the host. The application makes use of two environment variable:
# 1: DB_Host with the value mysql-db.
# 2: DB_Password with the value db_pass123.
# Make sure to attach it to the newly created network called wp-mysql-network.

docker run -d --name=webapp -p 38080:8080 --env DB_Host=mysql-db --env DB_Password=db_pass123 --network=wp-mysql-network kodekloud/simple-webapp-mysql 
```

Identify what docker networks are currently running on host

```docker
docker network ls
```

The following can identify what network the current network the container is running on (type and details)

```docker
# docker inspect {container name or container id}
docker inspect alpine-1

# under the output, check the "Networks" field
```

To inspect the network itself  

```docker
# docker inspect {network id or name}
docker inspect 909231e1
```

To create a user-defined network
```docker
docker network create \
    --drive=bridge \
    --subnet=182.18.0.0/16
    --gateway=182.18.0.0
    custom-isolated-network

# "docker ls" will then show a network by the name of "custom-isolated-network"
```

## **Docker Registry**

<img width="439" alt="image" src="https://user-images.githubusercontent.com/48065693/216210483-478bbd48-6581-4d4f-8a69-694847625168.png">

Deploying a private registry:

```docker
# Run a registry server with name equals to my-registry using registry:2 image with host port set to 5000, and restart policy set to always.

docker run -d -p 5000:5000 --restart=always --name my-registry registry:2
```

Create docker image with a tag url and push to private registry
```docker
# push two images for now .i.e. nginx:latest

docker image tag nginx:latest localhost:5000/nginx:latest
```
