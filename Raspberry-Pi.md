## Setup
* Wired Network
```
$ vim /etc/dhcpcd.conf
```
```
interface eth0
static ip_address=192.168.2.2/24
static routers=192.168.2.1
static domain_name_servers=168.126.63.1
```
* SSH Setup with Terminal
  * https://phoenixnap.com/kb/enable-ssh-raspberry-pi