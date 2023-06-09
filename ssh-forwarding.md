
## Reference
* SSH Tunneling: Examples, Command, Server Config
  * https://www.ssh.com/academy/ssh/tunneling-example
* SSH Port forwarding
  * https://podalirius.net/en/articles/ssh-port-forwarding/
* SSH Port Forwarding 이해하기 (해커의 관점에서의 이론)
  * https://itsaessak.tistory.com/171
* Create your own Virtual Private Network for SSH with Putty
  * https://www.filecloud.com/blog/create-your-own-virtual-private-network-for-ssh-with-putty/
* How to Remote Access IoT SSH over the Internet
  * https://www.socketxp.com/iot/remote-access-iot-ssh-over-the-internet/
* 150. [SSH, Network] SSH 포트 포워딩(SSH 터널링)의 개념 및 사용 방법
  * https://blog.naver.com/PostView.naver?blogId=alice_k106&logNo=221364560794
  * https://blog.naver.com/alice_k106/221364560794
* 서버에서 원격시스템 접근
  * https://system-monitoring.readthedocs.io/en/latest/ssh.html
* SSH 리버스 터널링 접속하기
  * https://modera.tistory.com/149
* reverse-ssh-port-forwarding
  * https://toic.org/blog/2009/reverse-ssh-port-forwarding/
* SSH tunnel as systemd service
  * https://ivanmorenoj.medium.com/ssh-tunnel-as-systemd-service-3c53bd157ac1

## Example
* Client Side (Target to connect)
```
wom@nesfr7-01:~$ ssh -R 8585:localhost:22 -i aws_us_west_1.pem ubuntu@54.193.231.0
Welcome to Ubuntu 20.04.6 LTS (GNU/Linux 5.15.0-1033-aws x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/advantage

  System information as of Tue May  2 08:42:36 UTC 2023

  System load:  0.0                Processes:             101
  Usage of /:   10.5% of 15.32GB   Users logged in:       1
  Memory usage: 9%                 IPv4 address for eth0: 172.31.13.19
  Swap usage:   0%


 * Introducing Expanded Security Maintenance for Applications.
   Receive updates to over 25,000 software packages with your
   Ubuntu Pro subscription. Free for personal use.

     https://ubuntu.com/aws/pro

Expanded Security Maintenance for Applications is not enabled.

0 updates can be applied immediately.

Enable ESM Apps to receive additional future security updates.
See https://ubuntu.com/esm or run: sudo pro status


The list of available updates is more than a week old.
To check for new updates run: sudo apt update
New release '22.04.2 LTS' available.
Run 'do-release-upgrade' to upgrade to it.


Last login: Tue May  2 08:33:37 2023 from 221.150.237.133
ubuntu@ip-172-31-13-19:~$
```

* Proxy Server Side
```
ubuntu@ip-172-31-13-19:~$ ssh wom@localhost -p 8585
wom@localhost's password: 
Welcome to Ubuntu 20.04.4 LTS (GNU/Linux 5.10.104-tegra aarch64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/advantage

This system has been minimized by removing packages and content that are
not required on a system that users do not log into.

To restore this content, you can run the 'unminimize' command.

 * Introducing Expanded Security Maintenance for Applications.
   Receive updates to over 25,000 software packages with your
   Ubuntu Pro subscription. Free for personal use.

     https://ubuntu.com/pro

314 updates can be applied immediately.
238 of these updates are standard security updates.
To see these additional updates run: apt list --upgradable

Last login: Tue May  2 17:34:14 2023 from 192.168.0.13
wom@nesfr7-01:~$
```

### Port Check
```
sudo netstat -ap | grep 8588
```
```