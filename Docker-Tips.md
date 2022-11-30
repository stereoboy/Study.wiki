## 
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


## Use non-root id
* get `<user_name>`, `<uid>` from `id -u`, `<gid>` from `id -g`
* access as root: `docker exec -it <container> /bin/bash`
```
apt-get install sudo 
groupadd -g <gid> <user_name>
useradd -m -r -u <uid> -g <user_name> <user_name> // -m for creating home directory /home/<user_name>
passwd <user_name>
usermod -aG sudo,adm <user_name>
```
* access as user_name: `docker exec -it --user $(id -u):$(id -g)`
```

```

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