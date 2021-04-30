## References
* https://github.com/GStreamer/gst-rtsp-server
## Tutorials
* https://github.com/GStreamer/gst-rtsp-server/examples

### [GStreamer] RTSP Server 구축 with FFmpeg Player(gst-rtsp-server)
* https://argc.tistory.com/346
* server
```
$ ./gst-rtsp-server/examples/test_video 
```
* client
```
$ ffplay rtsp://192.168.0.224:8554/test
```