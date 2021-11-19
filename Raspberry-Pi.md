## Setup
* Wired Network
```
$ vim /etc/dhcpcd.conf
```
```
interface eth0
static ip_address=192.168.2.2/24
static routers=192.168.2.1
static domain_name_servers=168.126.63.1 8.8.8.8
```
* SSH Setup with Terminal
  * https://phoenixnap.com/kb/enable-ssh-raspberry-pi

* sharing connection to other pcs via wired-ethernet 
  ```
  $ nm-connection-editor // Old-type connection editor
  ```
  * https://askubuntu.com/questions/169473/sharing-connection-to-other-pcs-via-wired-ethernet

* Setup Hangul
  * http://leechoong.com/posts/2017/raspberrypi_korean/
  ```
  $ sudo apt-get install ibus ibus-hangul fonts-unfonts-core
  ```
