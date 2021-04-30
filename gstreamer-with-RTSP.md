## References
* https://github.com/GStreamer/gst-rtsp-server
* https://bluexmas.tistory.com/1155
* https://challenger100.wordpress.com/2018/12/22/gst-rtsp-server-%EC%82%BD%EC%A7%88%EA%B8%B0-1/
* https://blog.daum.net/4dearlife/9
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