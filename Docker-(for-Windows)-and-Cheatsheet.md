# Installation
Docker is now supported for windows and also allows for creating windows based images. To work on windows locally, you must enable Hyper-V in the Windows Features
![Windows Features](https://adonisv79.github.io/bytecommander.com/images/docker/WindowsRequirementHyperV.png)

Next, let us install the official installer for windows. Go to [Docker for windows on DockerHub](https://hub.docker.com/editions/community/docker-ce-desktop-windows/) and click the download button. Run the executable and follow the instructions step by step.

Note: There is an option that states to use 'Windows Containers'. don't use that. It is ok to switch later but this feature for now is useless if you will be using 3rd party made images like Redis whoc does not have an image built on Windows.

# Commonly used images
The dockerhub offers a lot of publicly made images for anything. just visit [https://hub.docker.com/search?q=&type=image](https://hub.docker.com/search?q=&type=image)

# Commands
Get current version (also usefull for checking if docker is installed and running)
```
docker --version
```

Run a docker container. This will spawn a run-time instance from an existing image in your machine (thru the Docker Daemon). if the image does not exist, it will try to locate it in dockerhub and download the image first.
```
// run 'docker run --help' for more options
docker run hello-world
docker run --name "my-redis" -p 6379:6379 redis:latest
// most common used attributes are -i (enable STDIN) and -t (use TTY or terminal)
// -- name obviously gives it a name
// -p assigns an internal (container) port to the machine's actual port.
```

Get list of running containers
```
docker ps -a
```

Get IP Address of a running container
```
docker inspect --format='{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' redis-sessions
```

Renaming docker containers
```
// docker rename {old-name} {new-name}
docker my-redis redis-sessions
```

Start, Stop, Restart
```
// docker {start/stop/restart} {container-name}
docker restart redis-sessions
```

Get list of images
```
docker images
```

Pull an image from dockerhub
```
docker pull redis
```

Remove all unused images, containers, volumes and network (add -a to remove even used ones)
```
docker system prune
```

remove a specific image
```
// format: docker rmi {ImageID}
docker rmi redis:latest
```