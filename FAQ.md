### Some C++ STL things are not recognized

There are at least three sets of implicit include paths. They take effect without your `-I` option in `.cquery` or `compile_commands.json`

```c++
// system C header, usually in /usr/include
#include <stdio.h>
// In Clang resource directory
#include <stddef.h>
// system C++ header. The location varies among distributions, e.g. /usr/include/c++/{6,7.2.1}   /usr/lib/gcc/x86_64-pc-linux-gnu/6.4.0/include/g++-v6 (probably on Gentoo)
#include <new>
```

The relative path of `build/release/bin/cquery` and `build/release/lib/clang***/lib/clang/*.*.*` cannot change, otherwise `build/release/lib/clang***/lib/libclang.so.*` (used by cquery) cannot find the Clang resource directory.

```bash
./waf configure --prefix /tmp/opt && ./waf install
```

If you want the cquery binary at a specific location use a symlink - do not move the binary itself.