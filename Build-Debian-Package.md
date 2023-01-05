# References
* https://www.debian.org/doc/manuals/debmake-doc/ch04.en.html
* edit `Makefile`, orgarnize indent with `tab`
* edit `debian/source/include-binaries`

## with `debmake`
```
debian/debhello/usr/bin/hello
src/hello
```
```
tar czvf debhello-0.0.tar.gz ./debhello-0.0
```

## with `dpkg-buildpackage -us -uc`
```
dpkg-buildpackage -b -us -uc // -b binary only
```
