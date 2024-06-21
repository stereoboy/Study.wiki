## Links
* [WebRTC GStreamer](https://github.com/stereoboy/gstreamer_samples/wiki/WebRTC-Examples)

## References
* Official Site
  * https://webrtc.org/
  * https://www.linux-projects.org/uv4l/tutorials/turn-mjpeg-stream-into-camera/
* World Wide Web Consortium
  * WebRTC: Real-Time Communication in Browsers [W3C Recommendation](https://www.w3.org/standards/types#REC)
    * https://www.w3.org/TR/webrtc/
* WebRTC Samples
  * https://webrtc.github.io/samples

* MDN (Mozilla Developer Network
  * https://developer.mozilla.org/ko/docs/Web/API/WebRTC_API
* WOWZA
  * https://www.wowza.com/blog/webrtc-signaling-servers
* Kurento
  * https://doc-kurento.readthedocs.io/en/latest/

### Developer Blogs
* Get started with WebRTC
  * https://web.dev/articles/webrtc-basics
  * https://web.dev/articles/webrtc-infrastructure

* WebRTC Fundamentals
  * https://developer.ridgerun.com/wiki/index.php/GstWebRTC_-_WebRTC_Fundamentals

* WebRTC Developer's Pages
  * https://github.com/webrtcHacks
  * https://webrtchacks.com/

* WebRTC - The technology that powers Google Meet/Hangout, Facebook Messenger and Discord
  * https://dev.to/calvinqc/webrtc-the-technology-that-powers-google-meet-hangout-facebook-messenger-and-discord-4j67
* How JavaScript works: WebRTC and the mechanics of peer to peer networking
  * https://medium.com/sessionstack-blog/how-javascript-works-webrtc-and-the-mechanics-of-peer-to-peer-connectivity-87cc56c1d0ab  
* Build a Webcam Communication App using WebRTC
  * https://medium.com/bitsrc/build-a-webcam-communication-app-using-webrtc-9737384e84be
* Introducing-WebRTC
  * https://wormwlrm.github.io/2021/01/24/Introducing-WebRTC.html
* WebRTC란?
  * https://medium.com/@hyun.sang/webrtc-webrtc%EB%9E%80-43df68cbe511
* STUN TURN 서버의 이해
  * https://andonekwon.tistory.com/59
  * https://velog.io/@jupiter-j/WebRTC%EB%9E%80
  * https://doublem.org/webrtc-story-02/#:~:text=WebRTC%EB%8A%94%20%EC%8B%A4%EC%8B%9C%EA%B0%84%20%EC%9D%8C%EC%84%B1%2C%20%EC%98%81%EC%83%81,%EB%A5%BC%20%EC%8B%9C%EA%B7%B8%EB%84%90%EB%A7%81%20Signalling%20%EC%9D%B4%EB%9D%BC%EA%B3%A0%20%EB%B6%80%EB%A5%B8%EB%8B%A4.
  * https://brunch.co.kr/@linecard/156

### Lectures
* Real time communication with WebRTC
  * https://codelabs.developers.google.com/codelabs/webrtc-web/#0

* Practical WebRTC: A Complete WebRTC Bootcamp for Beginners [Video]
  * https://www.packtpub.com/product/practical-webrtc-a-complete-webrtc-bootcamp-for-beginners-video/9781801810012

* WebRTC and VoIP WebRTC.Ventures course

  [<img src="https://img.youtube.com/vi/QJMM758oCYk/0.jpg" alt="drawing" width="480"/>](https://youtu.be/QJMM758oCYk)

    * https://www.youtube.com/playlist?list=PLayYqdnyegt0qX8EfEGExxZF3DxkyA1Dj

* WebRTC Crash Course

  [<img src="https://img.youtube.com/vi/FExZvpVvYxA/0.jpg" alt="drawing" width="480"/>](https://youtu.be/FExZvpVvYxA)

* WebRTC Tutorial - How does WebRTC work?

  [<img src="https://img.youtube.com/vi/2Z2PDsqgJP8/0.jpg" alt="drawing" width="480"/>](https://youtu.be/2Z2PDsqgJP8)


* React Video Chat App | WebRTC Video Chat Zoom Clone | Tabnine
  
  [<img src="https://img.youtube.com/vi/oxFr7we3LC8/0.jpg" alt="drawing" width="480"/>](https://youtu.be/oxFr7we3LC8)

* WebRTC PeerJS: How To Create A Video Chat App With WebRTC

  [<img src="https://img.youtube.com/vi/DvlyzDZDEq4/1.jpg" alt="drawing" width="480"/>](https://youtu.be/DvlyzDZDEq4)

  * https://www.youtube.com/watch?v=DvlyzDZDEq4&t=145s
  * https://github.com/nodesource/distributions#installation-instructions
  * https://peerjs.com/
  * https://github.com/peers/peerjs-server
  
* WebRTC PeerJS
  * https://jinhyukoo.github.io/js/2020/12/13/peerJS%EC%82%AC%EC%9A%A9%ED%95%B4%EB%B3%B4%EA%B8%B0.html
  * https://blog.naver.com/PostView.naver?blogId=sooni_&logNo=222221691997
  * https://rajbharathmail.medium.com/webrtc-video-conference-using-stun-turn-server-with-peer-js-53ec15ee3dc8

  * PeerJS로 WebRTC 쉽게 사용해보기
    * https://velog.io/@mgm-dev/PeerJS%EB%A1%9C-WebRTC-%EC%89%BD%EA%B2%8C-%EC%82%AC%EC%9A%A9%ED%95%B4%EB%B3%B4%EA%B8%B0
### GStreamer + WebRTC
* https://blogs.igalia.com/llepage/webrtc-gstreamer-and-html5-part-1/
* https://blogs.igalia.com/llepage/webrtc-gstreamer-and-html5-part-2/

### Full Examples with Signalling
#### UV4L webrtc + stuntman 
* https://github.com/PietroAvolio/uv4l-webrtc-raspberry-pi
  * 
#### STUN Server
* Coturn
  * https://github.com/coturn/coturn
* STUNTMAN
  * https://www.stunprotocol.org/
  * Git Repository
    * https://github.com/jselbie/stunserver
* TURN Server Test Page
  * https://webrtc.github.io/samples/src/content/peerconnection/trickle-ice/

```
pip install pystun3
```
```
import stun
nat_type, external_ip, external_port = stun.get_ip_info(stun_host="stun.l.google.com", stun_port=19302, source_port=8080)


print(nat_type)
print(external_ip)
print(external_port)
```
```
Traceback (most recent call last):
  File "/home/wom/jylee/gstreamer_samples/remote/./use_stun2.py", line 6, in <module>
    nat_type, external_ip, external_port = stun.get_ip_info(stun_host="stun.l.google.com", stun_port=19302, source_port=443)
  File "/home/wom/.local/lib/python3.10/site-packages/stun/__init__.py", line 249, in get_ip_info
    s.bind((source_ip, source_port))
PermissionError: [Errno 13] Permission denied
wom@wom:~/jylee/gstreamer_samples/remote (main)$ fg
vim ./use_stun2.py

[1]+  Stopped                 vim ./use_stun2.py
wom@wom:~/jylee/gstreamer_samples/remote (main)$ python3 ./use_stun2.py 
Full Cone
221.150.237.133

```

* STUN and netcat Demo
  * https://stackoverflow.com/questions/40286563/send-udp-to-client-behind-a-nat-using-stun
  * https://unix.stackexchange.com/questions/592086/netcat-nc-getnameinfo-temporary-failure-in-name-resolution
```
wom@wom:~$ nc -u -p 22948 54.193.231.0 5009
XXXXXtest
test
test
test
test
------------------------------------------------
ubuntu@ip-172-31-13-19:~/gstreamer_samples/remote/relay$ nc -v -u  -p 5009 221.150.237.133 22948                                                                                                               
Connection to 221.150.237.133 22948 port [udp/*] succeeded!
test
test
test
test
test


```

* stun-client on ubuntu
  * https://manpages.ubuntu.com/manpages/jammy/man1/stun.1.html
  * https://stackoverflow.com/questions/69501464/python3-getting-external-port-from-stun-server
```
sudo apt-get install stun-client
...
stun stun.l.google.com:19302  0 -v
STUN client version 0.97
running test number 0
Opened port 28039 with fd 3
Opened port 28040 with fd 4
Encoding stun message: 
Encoding ChangeRequest: 0

About to send msg of len 28 to 172.217.213.127:19302
Encoding stun message: 
Encoding ChangeRequest: 4

About to send msg of len 28 to 172.217.213.127:19302
Encoding stun message: 
Encoding ChangeRequest: 2

About to send msg of len 28 to 172.217.213.127:19302
Received stun message: 32 bytes
MappedAddress = 211.210.70.216:28039
Received message of type 257  id=1
Encoding stun message: 
Encoding ChangeRequest: 4

About to send msg of len 28 to 172.217.213.127:19302
Encoding stun message: 
Encoding ChangeRequest: 2

About to send msg of len 28 to 172.217.213.127:19302
Encoding stun message: 
Encoding ChangeRequest: 0

About to send msg of len 28 to 211.210.70.216:28039
Received stun message: 32 bytes
MappedAddress = 211.210.70.216:28040
Received message of type 257  id=2
Received stun message: 32 bytes
MappedAddress = 211.210.70.216:28040
Received message of type 257  id=3
Received stun message: 32 bytes
MappedAddress = 211.210.70.216:28040
Received message of type 257  id=2
Received stun message: 32 bytes
MappedAddress = 211.210.70.216:28040
Received message of type 257  id=3
Encoding stun message: 
Encoding ChangeRequest: 0

About to send msg of len 28 to 211.210.70.216:28039
Encoding stun message: 
Encoding ChangeRequest: 0

About to send msg of len 28 to 211.210.70.216:28039
Encoding stun message: 
Encoding ChangeRequest: 0

About to send msg of len 28 to 211.210.70.216:28039
Encoding stun message: 
Encoding ChangeRequest: 0

About to send msg of len 28 to 211.210.70.216:28039
Encoding stun message: 
Encoding ChangeRequest: 0

About to send msg of len 28 to 211.210.70.216:28039
Encoding stun message: 
Encoding ChangeRequest: 0

About to send msg of len 28 to 211.210.70.216:28039
test I = 1
test II = 1
test III = 1
test I(2) = 0
is nat  = 1
mapped IP same = 1
hairpin = 0
preserver port = 1
Primary: Independent Mapping, Independent Filter, preserves ports, no hairpin	
Return value is 0x000013

```

## Hole Punching
*
* python-nat-hole-punching
  * https://github.com/dwoz/python-nat-hole-punching/tree/master
  ```
  python3 ./udp_server.py 0.0.0.0 5008
  2023-09-14 04:35:43,876 - connection from: ('221.150.237.133', 36956)
  2023-09-14 04:35:45,430 - connection from: ('221.150.237.133', 49954)
  2023-09-14 04:35:45,431 - server - send client info to: ('221.150.237.133', 36956)
  2023-09-14 04:35:45,431 - server - send client info to: ('221.150.237.133', 49954)
  ----------------------------------------------------
  python3 ./udp_client.py 54.193.231.0 5008
  client received: ('54.193.231.0', 5008) b'221.150.237.133:36956'
  ----------------------------------------------------
  python3 ./udp_client.py 54.193.231.0 5008
  client received: ('54.193.231.0', 5008) b'221.150.237.133:49954' 
  ```

* KLDP Hole Punching 관련글
  * https://kldp.org/node/140106

* https://stackoverflow.com/questions/75153152/stun-use-external-ip-and-port-to-ping-client

```
from socket import *
import time
s0 = socket(AF_INET, SOCK_DGRAM)
s0.setsockopt(SOL_SOCKET, SO_BROADCAST, 1)
s0.bind(("0.0.0.0", 5008))
s1 = socket(AF_INET, SOCK_DGRAM)
s1.setsockopt(SOL_SOCKET, SO_BROADCAST, 1)
s1.bind(("0.0.0.0", 5009))
PEER_00_ADDR=('221.150.237.133',5000)
PEER_01_ADDR=('221.150.237.133',5001)
while True:
    print(s0.recvfrom(4096))
    s0.sendto(b"server", PEER_00_ADDR)
    print(s1.recvfrom(4096))
    s1.sendto(b"server", PEER_01_ADDR)
    time.sleep(0.2)

```
```
import socket
from stun import get_nat_type
import time

# Creating the socket
s = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
s.settimeout(1)
s.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
s.bind(("0.0.0.0",5000))

# Querying a STUN server to get IP address and port
nat_type, nat = get_nat_type(s, source_ip="0.0.0.0", source_port=5000, stun_host="stun.l.google.com", stun_port=19302)
external_ip = nat['ExternalIP']
external_port = nat['ExternalPort']

print(nat_type)
print(nat)
# Displaying STUN data and listening for client B  to send data
print("Punch hole: ('{0}',{1})".format(external_ip, external_port))
print("listening port for incoming data")
while True:
    try:
        print("connection to server")
        s.sendto(b"peer0", ('54.193.231.0',5008))
        print(s.recvfrom(4096))
        print("sending to peer01")
        s.sendto(b"hey!", ('221.150.237.133',5001))
        time.sleep(0.2)
#    print(s.recvfrom(4096))
    except Exception as e:
        print(e)
```
```
import socket
from stun import get_nat_type
import time

# Creating the socket
s = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
s.settimeout(1)
s.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
s.bind(("0.0.0.0",5001))

# Querying a STUN server to get IP address and port
nat_type, nat = get_nat_type(s, source_ip="0.0.0.0", source_port=5001, stun_host="stun.l.google.com", stun_port=19302)
external_ip = nat['ExternalIP']
external_port = nat['ExternalPort']

print(nat_type)
print(nat)

# Displaying STUN data and listening for client B  to send data
print("Punch hole: ('{0}',{1})".format(external_ip, external_port))
print("listening port for incoming data")

while True:
    try:
        print("connection to server")
        s.sendto(b"peer1", ('54.193.231.0',5009))
        print(s.recvfrom(4096))
        time.sleep(0.2)
        print(s.recvfrom(4096))
    #    s.sendto(b"hey!", ('221.150.237.133',5000))
    except Exception as e:
        print(e)
```