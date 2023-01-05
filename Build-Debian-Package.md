# References
* Guide for Debian Maintainers
  * https://www.debian.org/doc/manuals/debmake-doc/ch04.en.html
  * edit `Makefile`, orgarnize indent with `tab`
  * edit `debian/source/include-binaries`
* Debian New Maintainers' Guide (Old version)
  * https://www.debian.org/doc/manuals/maint-guide/build.en.html
* `{pre,post}{inst,rm}`
  * https://ivanitlearning.wordpress.com/2019/10/27/writing-your-own-deb-package/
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
dpkg-build package -b -us -uc // -b binary only
```
### 
* https://www.debian.org/doc/manuals/maint-guide/build.en.html#quickrebuild
```
fakeroot debian/rules binary
or
fakeroot debian/rules build
```

