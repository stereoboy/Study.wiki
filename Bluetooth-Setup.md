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


## 

<html><head></head><body><p>The error message:</p>
<pre><code>bluetoothd[1136]: Can't get HIDP connection info  
Rejected connection from !bonded device 98:7A:14:86:D9:32  
</code></pre>
<p>suggests that your <strong>Bluetooth joystick/gamepad</strong> is not properly paired (bonded) with your Ubuntu system.</p>
<hr>
<h2><strong>🛠 Fix: Pair and Trust the Bluetooth Device</strong></h2>
<p>You need to <strong>remove, pair, and trust</strong> the Bluetooth controller properly.</p>
<h3><strong>1️⃣ Remove the Existing Pairing</strong></h3>
<p>Run the following command to list connected devices:</p>
<pre><code class="language-bash">bluetoothctl devices
</code></pre>
<p>If you see your joystick’s MAC address (<code inline="">98:7A:14:86:D9:32</code>), remove it:</p>
<pre><code class="language-bash">bluetoothctl remove 98:7A:14:86:D9:32
</code></pre>
<hr>
<h3><strong>2️⃣ Restart Bluetooth Service</strong></h3>
<pre><code class="language-bash">sudo systemctl restart bluetooth
</code></pre>
<hr>
<h3><strong>3️⃣ Manually Pair and Trust the Device</strong></h3>
<p>Now, try pairing the joystick again using <code inline="">bluetoothctl</code>:</p>
<pre><code class="language-bash">bluetoothctl
</code></pre>
<p>Inside the interactive shell:</p>
<pre><code class="language-bash">scan on
</code></pre>
<p>Wait until your device appears (with its MAC address), then run:</p>
<pre><code class="language-bash">pair 98:7A:14:86:D9:32
trust 98:7A:14:86:D9:32
connect 98:7A:14:86:D9:32
</code></pre>
<p>If it connects successfully, type:</p>
<pre><code class="language-bash">exit
</code></pre>
<hr>
<h3><strong>4️⃣ Enable HIDP (Human Interface Device Protocol)</strong></h3>
<p>Your joystick might require <strong>HIDP (HID over Bluetooth)</strong>. Enable it manually:</p>
<pre><code class="language-bash">sudo modprobe hidp
</code></pre>
<p>Make sure the kernel module loads at boot:</p>
<pre><code class="language-bash">echo "hidp" | sudo tee -a /etc/modules
</code></pre>
<hr>
<h3><strong>5️⃣ Verify Connection</strong></h3>
<p>Run:</p>
<pre><code class="language-bash">bluetoothctl info 98:7A:14:86:D9:32
</code></pre>
<p>It should show <code inline="">"Connected: yes"</code>.</p>
<p>Also, check if the joystick is recognized:</p>
<pre><code class="language-bash">ls /dev/input/js*
jstest /dev/input/js0
</code></pre>
<hr>
<h2><strong>🚀 Summary of Fixes</strong></h2>

Issue | Solution
-- | --
Device is not paired | bluetoothctl pair <MAC>
Device is not trusted | bluetoothctl trust <MAC>
HIDP error | sudo modprobe hidp
Bluetooth service issue | sudo systemctl restart bluetooth


<p>Try these steps and let me know if you need more help! 🚀</p></body></html>