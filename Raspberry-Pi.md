## Setup
### Setup Wired Network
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
### Setup Hangul
  * http://leechoong.com/posts/2017/raspberrypi_korean/
  ```
  $ sudo apt-get install ibus ibus-hangul fonts-unfonts-core
  ```


## sharing connection to other pcs via wired-ethernet

  * How to share wired network connection in 18.04
    * https://askubuntu.com/questions/1039907/how-to-share-wired-network-connection-in-18-04 
    ```
    $ nm-connection-editor // Old-type connection editor
    ```
    ```
    Warning! It's important to note that you may have to unplug and replug your network cable or reset the connection in order for it to work.
    ```
  * https://askubuntu.com/questions/169473/sharing-connection-to-other-pcs-via-wired-ethernet

## Hardware Setup

### Raspberry Pi3 Pin Mapping
* https://docs.microsoft.com/ko-kr/windows/iot-core/learn-about-hardware/pinmappings/pinmappingsrpi 
![](https://docs.microsoft.com/ko-kr/windows/iot-core/media/pinmappingsrpi/rp2_pinout.png)

* https://www.etechnophiles.com/raspberry-pi-3-gpio-pinout-pin-diagram-and-specs-in-detail-model-b/
![](https://www.etechnophiles.com/wp-content/uploads/2020/12/R-PI-pinout.jpg?ezimgfmt=rs%3Adevice%2Frscb40-1)