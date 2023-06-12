```
$ hcitool dev
Devices:
        hci0    D4:3B:04:A3:31:DE

$ hcitool -i hci0 scan
Scanning ...
	EC:83:50:EA:D6:5F	Xbox Wireless Controller
	9C:B6:D0:B7:CC:06	desktop
	D0:A4:6F:FB:CD:07	EVP-TV
	A0:67:20:FA:6F:6A	회의실TV

$ bluetoothctl trust EC:83:50:EA:D6:5F                                                     
[CHG] Device EC:83:50:EA:D6:5F Trusted: yes                                                            
Changing EC:83:50:EA:D6:5F trust succeeded

$ bluetoothctl connect EC:83:50:EA:D6:5F 
Attempting to connect to EC:83:50:EA:D6:5F
[CHG] Device EC:83:50:EA:D6:5F Connected: yes
[CHG] Device EC:83:50:EA:D6:5F Paired: yes
Connection successful

$ bluetoothctl paired-devices
Device EC:83:50:EA:D6:5F Xbox Wireless Controller
[CHG] Device 60:8A:68:2D:6F:8B RSSI: -81
[CHG] Device 61:13:12:DA:0F:97 RSSI: -51
```