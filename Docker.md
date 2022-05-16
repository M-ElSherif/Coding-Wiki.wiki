## Build image locally

[docker build command](https://docs.docker.com/engine/reference/commandline/build/)

```powershell

docker build -f .\DeploymentTool\Dockerfile -t deptool1 .
```
## Deploy Image into Container[

[docker create container and run image](https://docs.docker.com/language/nodejs/run-containers/)

```powershell
docker run -d -p 49152:80 deptool1
```