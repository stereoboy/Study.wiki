## References
* https://github.com/GStreamer/gst-rtsp-server
* https://bluexmas.tistory.com/1155
* https://challenger100.wordpress.com/2018/12/22/gst-rtsp-server-%EC%82%BD%EC%A7%88%EA%B8%B0-1/
* https://blog.daum.net/4dearlife/9
### (For References) VLC player로 RTSP Streaming Server 구성 및 출력하기 
* https://m.blog.naver.com/freepsw/221843681304
### (For References) ffmpeg rtsp with non-gst-rtsp-server
* https://realapril.tistory.com/41

## GStreamer github
* https://github.com/GStreamer/gst-rtsp-server

### Official Tutorials
* https://github.com/GStreamer/gst-rtsp-server/examples

### [GStreamer] RTSP Server(gst-rtsp-server) 구축 with FFmpeg Player
* https://argc.tistory.com/346
* server
```
$ ./gst-rtsp-server/examples/test_video 
```
* client
```
$ ffplay rtsp://192.168.0.224:8554/test
```

## Python gst-python gst-rtsp-server
  * https://github.com/superdump/pyrtsp
  * https://dkant.net/2019/05/17/Gstreamer01/


## HOW to DEBUG
* Debug Message Manipulation
  * https://stackoverflow.com/questions/6596764/streaming-webcam-with-rtsp
```
$ GST_DEBUG=0 ./test-launch --gst-debug=0 "v4l2src device=/dev/video0 ! videoconvert ! queue ! x264enc ! video/x-h264,alignment=au,stream-format=byte-stream,profile=main ! h264parse ! mpegtsmux name=muxer ! tsparse ! rtpmp2tpay name=pay0 pt=96 "
```
