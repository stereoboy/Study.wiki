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

```
gst-launch-1.0 v4l2src device=/dev/video1 ! image/jpeg, width=1920, height=1080, pixel-aspect-ratio=1/1, framerate=30/1 ! tee name=t ! queue ! rtpjpegpay ! udpsink host=" + headset_ip + " port=10000 t. ! queue ! avimux ! filesink location=eye.avi t. ! queue ! jpegdec ! autovideosink
```

```
gst-launch-1.0 udpsrc port=10001 ! application/x-rtp,encoding-name=JPEG,payload=26 ! rtpjpegdepay ! jpegdec ! autovideosink
```