# References
* Official WebSite
  * https://systemd.io/
  * Old Version: https://www.freedesktop.org/wiki/Software/systemd/
* Systemd Essentials: Working with Services, Units, and the Journal
  * https://www.digitalocean.com/community/tutorials/systemd-essentials-working-with-services-units-and-the-journal
* How To Use Systemctl to Manage Systemd Services and Units
  * https://www.digitalocean.com/community/tutorials/how-to-use-systemctl-to-manage-systemd-services-and-units
* RedHat Manual: Chapter 26. Systemd network targets and services
  * https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/8/html/configuring_and_managing_networking/systemd-network-targets-and-services_configuring-and-managing-networking#doc-wrapper
* systemd: RequiredBy versus WantedBy
  * https://debamax.com/blog/2020/06/14/systemd-requiredby-versus-wantedby/
* Writing a service that depends on Xorg
  * https://superuser.com/questions/759759/writing-a-service-that-depends-on-xorg
* Run Systemd Service After Display Manager
  * https://serverfault.com/questions/1092762/run-systemd-service-after-display-manager
* Why do most systemd examples contain WantedBy=multi-user.target?
  * https://unix.stackexchange.com/questions/506347/why-do-most-systemd-examples-contain-wantedby-multi-user-target
* Pass an environment variable from current shell to a systemd unit
  * https://unix.stackexchange.com/questions/383433/pass-an-environment-variable-from-current-shell-to-a-systemd-unit

* How to run script with systemd right before shutdown in Linux
  * https://www.golinuxcloud.com/run-script-with-systemd-before-shutdown-linux/
* How to run script with systemd at shutdown only (not at reboot)
  * https://www.golinuxcloud.com/run-script-with-systemd-at-shutdown-only-rhel/
* [Specifier resolution: %i and %I difference?](https://unix.stackexchange.com/questions/396978/specifier-resolution-i-and-i-difference)
  * https://unix.stackexchange.com/questions/396978/specifier-resolution-i-and-i-difference
### Network Configuration Synchronization Points
* Network connectivity has been estabilished
  * https://systemd.io/NETWORK_ONLINE/
* Running Services After the Network is up
  * https://www.freedesktop.org/wiki/Software/systemd/NetworkTarget/
### freedesktop systemd man
* https://www.freedesktop.org/software/systemd/man/systemd.unit.html
* https://www.freedesktop.org/software/systemd/man/systemd.service.html#
* https://www.freedesktop.org/software/systemd/man/systemd.kill.html#

### Arch Linux systemd/User
* https://wiki.archlinux.org/title/Systemd/User


# Install User-Service
```
mkdir -p ~/.config/systemd/user
ln -s /home/wom/jylee/work/nesfr_vr_system/nesfr_vr.service ~/.config/systemd/user/nesfr_vr.service


systemctl --user daemon-reload
systemctl --user enable nesfr_vr.service
systemctl --user restart nesfr_vr.service

systemctl --user disable nesfr_vr.service
```
* Logging
```
journalctl --user-unit nesfr_vr.service

journalctl --user-unit nesfr_vr.service -f //follow mode
```
## ~Install Service~
```
ln -s <path>/nesfr_vr.service /etc/systemd/system/nesfr_vr.service
sudo systemctl daemon-reload
sudo systemctl enable nesfr_vr.service
sudo systemctl restart nesfr_vr.service
```
* Debuging
```
journalctl -u nesfr_vr.service -f
```
## Anaysis
```
wom@nesfr4:~$  systemctl list-dependencies -a --system halt.target 
halt.target
● ├─plymouth-halt.service
● │ └─system.slice
● │   └─-.slice
● └─systemd-halt.service
●   ├─system.slice
●   │ └─-.slice
●   ├─final.target
●   │ └─snapd.system-shutdown.service
●   │   └─system.slice
●   │     └─-.slice
●   ├─shutdown.target
●   └─umount.target

```
```
wom@wom:~$ systemctl list-dependencies -a --system halt.target 
halt.target
○ ├─plymouth-halt.service
● │ └─system.slice
● │   └─-.slice
○ ├─plymouth-switch-root-initramfs.service
● │ └─system.slice
● │   └─-.slice
○ └─systemd-halt.service
●   ├─system.slice
●   │ └─-.slice
○   ├─final.target
○   │ └─snapd.system-shutdown.service
●   │   └─system.slice
●   │     └─-.slice
○   ├─shutdown.target
○   └─umount.target

```

## `logger` as logging util for system log
* https://manpages.ubuntu.com/manpages/focal/man1/logger.1.html
```
$ logger -p syslog.err test
```
```
jounalctl -f
Jun 13 18:09:25 nesfr7-01 wom[6082]: test      
```
