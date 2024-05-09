## Docker Compose
* DB Docker
  * https://hub.docker.com/_/mongo
* Docker Compose References
  * https://docs.docker.com/compose/  
  * https://seosh817.tistory.com/387#google_vignette
  * Docker Network Setup
    * https://www.daleseo.com/docker-networks/
  *  [How to connect to mongodb as a docker image from another container app](https://stackoverflow.com/questions/48058658/how-to-connect-to-mongodb-as-a-docker-image-from-another-container-app)

#### Defining your multi-container application with docker-compose.yml
  * https://learn.microsoft.com/ko-kr/dotnet/architecture/microservices/multi-container-microservice-net-applications/multi-container-applications-docker-compose


## Find my container's network ip
* https://stackoverflow.com/questions/43904562/docker-how-to-find-the-network-my-container-is-in
```
docker inspect <container_name> -f "{{json .NetworkSettings.Networks }}"
```

## Docker Build with Dockerfile
### DEBIAN_FRONTEND
#### Reference
```
sudo apt-get install debconf-doc
man 7 debconf
```
* https://stackoverflow.com/questions/49049949/how-to-accept-license-agreement-during-docker-build
* https://askubuntu.com/questions/972516/debian-frontend-environment-variable
* https://stackoverflow.com/questions/22466255/is-it-possible-to-answer-dialog-questions-when-installing-under-docker/35976127#35976127
* How to use dialog frontend such as `whiptail` or `dialog` to display question
  * https://github.com/ReproNim/neurodocker/issues/416
* How to use DEBIAN_FRONTEND in `Dockerfile`
  * https://hub.docker.com/r/oriaks/scenic/dockerfile/
* Hidden Option `DEBIAN_FRONTEND=teletype`
  * Official `debconf` git repository
    * https://salsa.debian.org/pkg-debconf/debconf/-/blob/master/Debconf/FrontEnd/Teletype.pm
#### Practice
```dockerfile
# to set automatic answer for interactive install
RUN echo "yes" | DEBIAN_FRONTEND="teletype" apt-get install -y /<debian_package>.deb 
```

## Docker Image Pruning
* https://www.digitalocean.com/community/tutorials/how-to-remove-docker-images-containers-and-volumes
* Remove all docker images
```
docker system prune -a
```
```
docker system prune -f
```
```
docker system prune
```
```
docker image prune -f
```

## Open Another shell
```
 docker exec -it <container> bash
```


## Use non-root id
* get `<user_name>`, `<uid>` from `id -u`, `<gid>` from `id -g` in **HOST**
* access as root: `docker exec -it <container> /bin/bash`
```
apt-get install sudo 
groupadd -g <gid> <user_name> // create group
useradd -m -r -u <uid> -g <user_name> <user_name> // create user, -m for creating home directory /home/<user_name>
passwd <user_name>                  
usermod -aG sudo,adm <user_name>  // set user into groups
```

* `sudo` setting
  * https://tuxthink.blogspot.com/2012/05/user-is-not-in-sudoers-file-this.html
> User is not in the sudoers file. This incident will be reported
> On using the sudo command if we see the error
> User is not in the sudoers file.  This incident will be reported
> This means that the user as whom we have logged in and are trying to run the command "sudo" does not have the permission to do so.
> Only the users listed in /etc/sudoers have the permission to use the command "sudo".
> To give the sudo permission to a user we need to add the user to the file /etc/sudoers file.
> Open the file /etc/sudoers as root.
```
sudo vi /etc/sudoers 
```
* Add the line
```
username ALL = (ALL) ALL 
```

* access as user_name: `docker exec -it --user $(id -u):$(id -g)` <container_name> /bin/bash`

## Use GUI

### X11 Rendering

```
XSOCK=/tmp/.X11-unix
XAUTH=/tmp/.docker.xauth
touch $XAUTH
xauth nlist $DISPLAY | sed -e 's/^..../ffff/' | xauth -f $XAUTH nmerge -

docker run  -it \
        --volume=$XSOCK:$XSOCK:rw \
        --volume=$XAUTH:$XAUTH:rw \
        --env="XAUTHORITY=${XAUTH}" \
        --env="DISPLAY"=${DISPLAY} \
    nvidia/cudagl:10.1-devel-ubuntu18.04 \
    /bin/bash
```
### 3D Rendering with NVIDIA Drivers
* References
  * http://wiki.ros.org/docker/Tutorials/GUI
  * http://wiki.ros.org/docker/Tutorials/Hardware%20Acceleration

```
XSOCK=/tmp/.X11-unix
XAUTH=/tmp/.docker.xauth
touch $XAUTH
xauth nlist $DISPLAY | sed -e 's/^..../ffff/' | xauth -f $XAUTH nmerge -

docker run  --gpus=all -it \
        --volume=$XSOCK:$XSOCK:rw \
        --volume=$XAUTH:$XAUTH:rw \
        --env="XAUTHORITY=${XAUTH}" \
        --env="DISPLAY=${DISPLAY}" \
        --env="NVIDIA_DRIVER_CAPABILITIES=all" \
   nvidia/cudagl:10.1-devel-ubuntu18.04  \
    /bin/bash
```
* Capabilities Setup
  * https://github.com/NVIDIA/nvidia-container-runtime#nvidia_driver_capabilities

## Use Docker Hub for sharing
* https://docs.docker.com/docker-hub/repos/