# References
* Official WebSite: System and Service Manager
  * https://systemd.io/
  * Old Version: https://www.freedesktop.org/wiki/Software/systemd/
* SUSE Linux Systemd Document
  * https://documentation.suse.com/smart/systems-management/html/systemd-basics/index.html
* Systemd Essentials: Working with Services, Units, and the Journal
  * https://www.digitalocean.com/community/tutorials/systemd-essentials-working-with-services-units-and-the-journal
* How To Use Systemctl to Manage Systemd Services and Units
  * https://www.digitalocean.com/community/tutorials/how-to-use-systemctl-to-manage-systemd-services-and-units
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
### RedHat Manual
* Chapter 16. Working with systemd unit files
  * https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/8/html/configuring_basic_system_settings/assembly_working-with-systemd-unit-files_configuring-basic-system-settings#ftn.idm140124231774944
* Chapter 26. Systemd network targets and services (/etc/systemd/system/service_name.service.d/*.conf to override)
  * https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/8/html/configuring_and_managing_networking/systemd-network-targets-and-services_configuring-and-managing-networking#doc-wrapper
### Network Configuration Synchronization Points
* Network connectivity has been estabilished
  * https://systemd.io/NETWORK_ONLINE
* Running Services After the Network is up
  * https://www.freedesktop.org/wiki/Software/systemd/NetworkTarget/
* [Saving 2 min by disabling Systemd-networkd-wait-online.service](https://forum.garudalinux.org/t/saving-2-min-by-disabling-systemd-networkd-wait-online-service/8978)
  * https://forum.garudalinux.org/t/saving-2-min-by-disabling-systemd-networkd-wait-online-service/8978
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
## Anaysis using `systemctl`
* `systemctl` manual
  * https://man7.org/linux/man-pages/man1/systemctl.1.html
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
```
$ systemctl list-dependencies   --after  network-online.target # units network-online.target waiting for
network-online.target
● ├─NetworkManager-wait-online.service
● └─network.target
○   ├─netplan-ovs-cleanup.service
●   ├─NetworkManager.service
○   ├─systemd-networkd.service
●   ├─systemd-resolved.service
●   ├─wpa_supplicant.service
●   └─network-pre.target
●     └─ufw.service

$ systemctl list-dependencies --all  --after  network-online.target  #recursively
network-online.target
● ├─NetworkManager-wait-online.service
● │ ├─NetworkManager.service
● │ │ ├─dbus.service
● │ │ │ ├─dbus.socket
● │ │ │ │ ├─-.mount
● │ │ │ │ │ ├─-.slice
○ │ │ │ │ │ └─blockdev@dev-disk-by\x2duuid-fbe559cc\x2dae0f\x2d4d4c\x2da2c4\x2d9b15529bcc8b.target
● │ │ │ │ ├─system.slice
● │ │ │ │ │ └─-.slice
● │ │ │ │ └─sysinit.target
...

$ systemctl list-dependencies   --before  network-online.target
network-online.target
○ ├─apt-daily-upgrade.service
○ ├─apt-daily.service
● ├─cups-browsed.service
● ├─docker.service
● ├─kerneloops.service
○ ├─motd-news.service
● ├─nfs-mountd.service
● ├─nfs-server.service
○ ├─rc-local.service
● ├─rpc-statd-notify.service
● ├─rpc-statd.service
○ ├─ua-timer.service
○ ├─ubuntu-advantage.service
● ├─update-notifier-download.timer
● ├─update-notifier-motd.timer
○ ├─whoopsie.service
○ └─shutdown.target
```
## `systemd-analyze`
* https://forum.garudalinux.org/t/saving-2-min-by-disabling-systemd-networkd-wait-online-service/8978
```
$ systemd-analyze 
Startup finished in 17.468s (firmware) + 491ms (loader) + 2.308s (kernel) + 22.769s (userspace) = 43.037s 
graphical.target reached after 22.717s in userspace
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
