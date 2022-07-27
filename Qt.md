# Reference
* https://www.qt.io/developers?hsLang=en
* doc.qt.io
  * https://doc.qt.io/
* qt wiki
  * https://wiki.qt.io/Main
## qt installer framework
* https://doc.qt.io/qtinstallerframework/
* https://github.com/seungin/today-i-learned/blob/master/qt/qt-installer-framework-tutorial.md 
# Items
## Install
* References
  * https://lucidar.me/en/dev-c-cpp/how-to-install-qt-creator-on-ubuntu-18-04/
  * https://vitux.com/compiling-your-first-qt-program-in-ubuntu/
```
sudo apt install build-essential qtcreator qt5-default
sudo apt install qt5-doc qtbase5-examples qtbase5-doc-html

sudo apt-get update
sudo apt-get install -y qt5-default qtcreator
sudo apt-get install -y qt5-doc qtbase5-examples qtbase5-doc-html
sudo apt-get install -y qt3d5-dev qt3d5-examples qt3d5-doc-html
sudo apt-get install -y qt3d-defaultgeometryloader-plugin
```
## Tools
* `qmake`
  * installed after installing package `qt5-default`
```
$ qmake -v
QMake version 3.1
Using Qt version 5.9.5 in /usr/lib/x86_64-linux-gnu
$qmake -query
QT_SYSROOT:
QT_INSTALL_PREFIX:/usr
QT_INSTALL_ARCHDATA:/usr/lib/x86_64-linux-gnu/qt5
QT_INSTALL_DATA:/usr/share/qt5
QT_INSTALL_DOCS:/usr/share/qt5/doc
QT_INSTALL_HEADERS:/usr/include/x86_64-linux-gnu/qt5
QT_INSTALL_LIBS:/usr/lib/x86_64-linux-gnu
QT_INSTALL_LIBEXECS:/usr/lib/x86_64-linux-gnu/qt5/libexec
QT_INSTALL_BINS:/usr/lib/qt5/bin
QT_INSTALL_TESTS:/usr/tests
QT_INSTALL_PLUGINS:/usr/lib/x86_64-linux-gnu/qt5/plugins
QT_INSTALL_IMPORTS:/usr/lib/x86_64-linux-gnu/qt5/imports
QT_INSTALL_QML:/usr/lib/x86_64-linux-gnu/qt5/qml
QT_INSTALL_TRANSLATIONS:/usr/share/qt5/translations
QT_INSTALL_CONFIGURATION:/etc/xdg
QT_INSTALL_EXAMPLES:/usr/lib/x86_64-linux-gnu/qt5/examples
QT_INSTALL_DEMOS:/usr/lib/x86_64-linux-gnu/qt5/examples
QT_HOST_PREFIX:/usr
QT_HOST_DATA:/usr/lib/x86_64-linux-gnu/qt5
QT_HOST_BINS:/usr/lib/qt5/bin
QT_HOST_LIBS:/usr/lib/x86_64-linux-gnu
QMAKE_SPEC:linux-g++
QMAKE_XSPEC:linux-g++
QMAKE_VERSION:3.1
QT_VERSION:5.9.5
```

## Qt Installer Framework
* [https://bit.ly/2lWYdAo](https://www.youtube.com/redirect?event=video_description&redir_token=QUFFLUhqa1dUak9YUERHdHhmRno0Q3Voem83X3ZRUU9UQXxBQ3Jtc0tuUmN1SG9zYUJmTGVrSjZ1cjZMeDE1ME9ndjZHZnRZQVktb0VORHNnc1hnTFVHX0VEbHRSN1JrTEg3aUpCWGRDSUFMTHRkdml2VHFiaXhUVzZzNVpsdE4yZDJ4VzN1U0pWR1JESU4ycjlxenF5UlE5NA&q=https%3A%2F%2Fbit.ly%2F2lWYdAo&v=9G9_7czvGpY)

[<img src="https://img.youtube.com/vi/9G9_7czvGpY/0.jpg" alt="drawing" width="720"/>](https://youtu.be/9G9_7czvGpY)


* https://github.com/qtproject/installer-framework/tree/3.2.3
```
sudo apt-get install qtdeclarative5-private-dev qtbase5-private-dev  
```