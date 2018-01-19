### Some C++ STL things are not recognized

There are at least 

```c++
// system C header, usually in /usr/include
#include <stdio.h>
// In Clang resource directory
#include <stddef.h>
// system C++ header. The location varies among distributions, e.g. /usr/include/c++/{6,7.2.1}   /usr/lib/gcc/x86_64-pc-linux-gnu/6.4.0/include/g++-v6 (probably on Gentoo)
#include <new>
```