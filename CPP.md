* Convert int into string with C macro
  * https://medium.com/@hauyang/convert-int-into-string-with-c-macro-125eeaa71600
```
#define _STR(X) #X
#define STR(X) _STR(X)
```