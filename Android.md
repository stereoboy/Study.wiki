### My Examples
* gst-tools-android
  * https://github.com/stereoboy/gst-tools-android/wiki
* gst-docs
  * https://github.com/stereoboy/gst-docs/wiki/
* gstreamer_samples/android
  * https://github.com/stereoboy/gstreamer_samples/wiki/Android

### Java Setup
* Oracle Java install
  * https://www.cherryservers.com/blog/how-to-install-java-on-ubuntu
* OpenJDK Install
  * https://www.digitalocean.com/community/tutorials/how-to-install-java-with-apt-on-ubuntu-22-04

#### `JAVA_HOME` setup
```
sudo update-alternatives --config java
There are 3 choices for the alternative java (providing /usr/bin/java).

  Selection    Path                                         Priority   Status
------------------------------------------------------------
  0            /usr/lib/jvm/java-17-openjdk-amd64/bin/java   1711      auto mode
  1            /usr/lib/jvm/java-11-openjdk-amd64/bin/java   1111      manual mode
  2            /usr/lib/jvm/java-17-openjdk-amd64/bin/java   1711      manual mode
* 3            /usr/lib/jvm/java-17-oracle/bin/java          1091      manual mode
```
```
export JAVA_HOME=/usr/lib/jvm/java-17-oracle/
```

### BUild on command line
* 
```
gradlew -q projects
```
```

```
