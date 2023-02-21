
# Basic Utils
## `ldconfig` & `/etc/ld.so.conf`
* https://unix.stackexchange.com/questions/425251/using-ldconfig-and-ld-so-conf-versus-ld-library-path
* Tools for dynamic library loading

## `ipcs -m`
* https://reakwon.tistory.com/96
```
$ ipcs -m

------ Shared Memory Segments --------
key        shmid      owner      perms      bytes      nattch     status      
0xffffffff 2          wom        232        1024       0                       
0x4101000a 3          wom        666        1024       1                       
0x4101000b 4          wom        666        1024       1                       
0x4101000c 5          wom        666        1024       1                       
0x4101000d 6          wom        666        1024       1                       
0x4101000e 7          wom        666        1024       1                       
0x4101000f 8          wom        666        1024       1                       
0x41010010 9          wom        666        1024       1                       
0x41010011 10         wom        666        1024       1      
```
## `cpp` to print defined macros recursively
* https://stackoverflow.com/questions/503878/how-to-know-what-the-errno-means
```
cpp -dM /usr/include/errno.h | grep 'define E' | sort -n -k 3
```
## `diff`
```diff
diff --color  -u test0.txt test1.txt 
--- test0.txt	2022-12-21 13:13:54.344511510 +0900
+++ test1.txt	2022-12-21 13:13:47.704507874 +0900
@@ -1,5 +1,5 @@
 abcdefg
 fadsafdf
-adfafadsf
-fdsfaadsf
+fadfadfadfadsfad
 adfadfasd
+
```
# Network Utils
## `nmcli`: network device setup
* https://unix.stackexchange.com/questions/264452/how-to-update-the-gateway-with-nmcli
## `brctl`: bridge setup
* https://wiki.debian.org/BridgeNetworkConnections
* https://wiki.archlinux.org/title/network_bridge
* https://superuser.com/questions/709879/setting-up-a-wifi-hotspot-with-brctl-and-hostapd
* https://serverfault.com/questions/152363/bridging-wlan0-to-eth0
* https://siamdaarc.tistory.com/107#:~:text=%EB%A6%AC%EB%88%85%EC%8A%A4%EC%97%90%EC%84%9C%20%EB%B8%8C%EB%A6%AC%EC%A7%80%EB%A5%BC%20%EC%B6%94%EA%B0%80%ED%95%98%EB%8A%94%20%EB%AA%85%EB%A0%B9%EC%96%B4%EC%9D%B4%EB%8B%A4.

## `iptables`
* https://phoenixnap.com/kb/iptables-delete-rule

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

```
$ ubuntu-drivers list
nvidia-driver-525, (kernel modules provided by linux-modules-nvidia-525-generic)
nvidia-driver-418-server, (kernel modules provided by linux-modules-nvidia-418-server-generic)
nvidia-driver-515-server, (kernel modules provided by linux-modules-nvidia-515-server-generic)
nvidia-driver-470, (kernel modules provided by linux-modules-nvidia-470-generic)
nvidia-driver-510, (kernel modules provided by linux-modules-nvidia-510-generic)
nvidia-driver-450-server, (kernel modules provided by linux-modules-nvidia-450-server-generic)
nvidia-driver-470-server, (kernel modules provided by linux-modules-nvidia-470-server-generic)
nvidia-driver-515, (kernel modules provided by linux-modules-nvidia-515-generic)
nvidia-driver-525-server, (kernel modules provided by nvidia-dkms-525-server)
nvidia-driver-390, (kernel modules provided by linux-modules-nvidia-390-generic)

```


### Intel integrated HD graphics for Display, NVIDIA-GPU for CUDA
```
## check display card and driver status
sudo lshw -c display
# or sudo lshw -c video

## check loaded display card and driver
lsmod | grep nvidia
# or nvidia-smi
# or lsmod | grep nouveau

## remove old Nvidia driver
sudo apt purge nvidia-*
# or sudo apt remove nvidia-*

## add driver repository
sudo add-apt-repository ppa:graphics-drivers/ppa

## identify suitable driver version
sudo ubuntu-drivers devices
## if ubuntu-drivers command not found
sudo apt install ubuntu-drivers-common

## install drivers from ppa database
sudo apt install nvidia-driver-430
# sudo apt install nvidia-XYXYX nvidia-settings
# v430 was the recommended and the latest by writing this gist

## this installs drivers from Nvidia
wget http://us.download.nvidia.com/tesla/418.67/NVIDIA-Linux-x86_64-418.67.run
# or wget http://us.download.nvidia.com/XFree86/Linux-x86_64/418.74/NVIDIA-Linux-x86_64-418.74.run
# supporting packages may need to be installed before running following
sudo bash ./NVIDIA-Linux-x86_64-418.67.run --dkms

## reboot
sudo reboot

## check driver details and settings
nvidia-smi or nvidia-settings

## select driver
prime-select query
## usage: sudo prime-select nvidia or sudo prime-select intel

## set nvidia
sudo prime-select nvidia 

## Reboot and Goto BIOS
## Set BIOS Display Setup as Integrated Graphics, not External GPU or External PCI
## connect HDMI cable to intel GPU Head
## Reboot

## display usage
dpkg -L nvidia-driver-430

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


## Window Mode
* How to switch boot target to text or GUI in systemd Linux
  * https://www.cyberciti.biz/faq/switch-boot-target-to-text-gui-in-systemd-linux/
```
systemctl get-default
sudo systemctl set-default multi-user.target
sudo systemctl reboot
```
```
systemctl get-default
sudo systemctl set-default graphical.target
sudo reboot
```
## `jounalctl -b -1` for Shutdown Process
* https://forums.linuxmint.com/viewtopic.php?t=232668
```
 Change the line in /etc/systemd/journald.conf from the compiled-in default...
#Storage=auto
```
## Power Key Setup
### Shut down immediately by Power Key

#### Graphical Mode
* On `gdm` 60secs delay set as default
* To off the delay setting, follow the line below
  * https://www.reddit.com/r/pop_os/comments/nwphr2/disable_60_seconds_delay_for_shutdown_restart/
  * https://ubuntuforums.org/archive/index.php/t-1903620.html
```sh
$ gsettings list-recursively | grep logout-prompt
org.gnome.SessionManager logout-prompt true
$ gsettings set org.gnome.SessionManager logout-prompt false
$ gsettings get  org.gnome.SessionManager logout-prompt
true
```
* https://manpages.ubuntu.com/manpages/bionic/man1/dconf.1.html
```
$ dconf write /org/gnome/gnome-session/logout-prompt false
$ dconf read /org/gnome/gnome-session/logout-prompt 
true
```
* use `dconf-editor` for editing SessionManager
  * https://askubuntu.com/questions/15262/graphical-editor-for-gsettings-dconf
#### Text Mode
* Nothing to do

#### Ignore Power Key

* https://ramenshin.tistory.com/444
```
sudo vim /etc/systemd/logind.conf
...
HandlePowerKey=ignore
...

sudo systemctl restart systemd-logind
```


# Dell Aurora Kernel Panics
* https://www.dell.com/community/Linux-General/Kernel-Panic-comfirmed/td-p/4687595


# Google Remote Setup for Ubuntu
* https://blog.naver.com/PostView.nhn?blogId=tinz6461&logNo=222296002269&parentCategoryNo=&categoryNo=54&viewDate=&isShowPopularPosts=true&from=search


# Hangul Korean Setup with `ibus` on Ubuntu
* https://greedywyatt.tistory.com/105