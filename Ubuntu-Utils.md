
# Basic Utils
## `ldconfig` & `/etc/ld.so.conf`
* https://unix.stackexchange.com/questions/425251/using-ldconfig-and-ld-so-conf-versus-ld-library-path
* Tools for dynamic library loading

# Package Utils

## Use `add-apt-repository`
* https://itsfoss.com/add-apt-repository-command-not-found/
```sh
sudo apt-get install software-properties-common
```
* How to use
  * https://linuxize.com/post/how-to-add-apt-repository-in-ubuntu/
## Install Graphics Drivers
```sh
sudo add-apt-repository ppa:graphics-drivers
sudo apt-get update
sudo apt-get install nvidia-driver-xxx
```

### Downgrade pkg version
```sh
apt-cache showpkg <package_name>
apt-cache show <package_name>
```

### Dell Aurora Kernel Panics
* https://www.dell.com/community/Linux-General/Kernel-Panic-comfirmed/td-p/4687595

