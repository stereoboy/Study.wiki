
# Basic Utils
## `ldconfig` & `/etc/ld.so.conf`
* https://unix.stackexchange.com/questions/425251/using-ldconfig-and-ld-so-conf-versus-ld-library-path
* Tools for dynamic library loading

# Package Utils
## Download Packages from Web
### Example of libeigen3-dev of bionic
* https://packages.ubuntu.com/bionic/libeigen3-dev
* https://packages.ubuntu.com/bionic/all/libeigen3-dev/download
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
* PPA Graphics-Drivers Team Page: https://launchpad.net/~graphics-drivers/+archive/ubuntu/ppa
### Downgrade pkg version
```sh
apt-cache showpkg <package_name>
apt-cache show <package_name>
```
```sh
apt-cache madison <package_name>

apt-cache madison vim
       vim | 2:8.1.2269-1ubuntu5.4 | http://ftp.daum.net/ubuntu focal-updates/main amd64 Packages
       vim | 2:8.1.2269-1ubuntu5.4 | http://ftp.daum.net/ubuntu focal-security/main amd64 Packages
       vim | 2:8.1.2269-1ubuntu5 | http://ftp.daum.net/ubuntu focal/main amd64 Packages
```
```sh
apt list -a vim
Listing... Done
vim/focal-updates,focal-security,now 2:8.1.2269-1ubuntu5.4 amd64 [installed]
vim/focal 2:8.1.2269-1ubuntu5 amd64

vim/focal-updates,focal-security 2:8.1.2269-1ubuntu5.4 i386
vim/focal 2:8.1.2269-1ubuntu5 i386
```
### Remove PPA Repository
```sh
sudo apt-add-repository --remove ppa:inivation-ppa/inivation-bionic
 Neuromorphic vision company.
Packages for Ubuntu Bionic 18.04 LTS.
 More info: https://launchpad.net/~inivation-ppa/+archive/ubuntu/inivation-bionic
Press [ENTER] to continue or Ctrl-c to cancel removing it.
```


# Dell Aurora Kernel Panics
* https://www.dell.com/community/Linux-General/Kernel-Panic-comfirmed/td-p/4687595

