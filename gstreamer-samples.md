## Remote

* Sender
```
gst-launch-1.0 v4l2src device=/dev/video1  ! \
image/jpeg, width=1920, height=1080, pixel-aspect-ratio=1/1, framerate=30/1 ! \
rtpjpegpay ! udpsink host=192.168.0.212 port=10000
```

* Receiver
```
gst-launch-1.0 udpsrc port=10000 buffer-size=2000000 ! \
application/x-rtp, media=\"video\", clock-rate=90000, encoding-name=\"JPEG\" ! \
rtpjpegdepay ! jpegdec ! videoconvert ! \
video/x-raw, format=\"RGB\" ! appsink name=appsink enable-last-sample=true drop=true max-buffers=2 sync=false

```