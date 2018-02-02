## Variants (debug/release/...)

### Default (`--variant=release`)

This should meet most users' need.

```bash
$ ./waf configure --prefix ~/.local/stow/cquery  # --prefix is optional, it specifies install directory
$ ./waf build    # -g -O3, built build/release/bin/cquery
$ ./waf install  # optional, copies the executable to $PREFIX/bin/cquery
```

### Debug (`--variant=debug`)

Use this setting if you want to use gdb/lldb to debug cquery.

```bash
$ ./waf configure --variant=debug
$ ./waf build --variant=debug  # -g -O0, built build/debug/bin/cquery
```

GCC sometimes emits better debug information, pass `--check-cxx-compiler=g++` if you want to use `g++` instead of `clang++` to build cquery.

### Address sanitizer (`--variant=asan`)

If you want to see if there is memory error or undefined behavior.

```bash
$ ./waf configure --variant=asan
$ ./waf build --variant=asan  # -g -O -fsanitize=address,undefined, built build/asan/bin/cquery
```

## System clang instead of bundled `clang+llvm-*-*-*`

Default build (`--variant=release`) uses bundled clang+llvm from <https://releases.llvm.org/>. If you have clang installed on your system and do not want to see `build/release/lib/clang+llvm-*-x86_64-*/` installed to your PREFIX:

```bash
# If you have `llvm-config-3.9` in your $PATH
# Specify `llvm-config` for /usr/bin/llvm-config
./waf configure --variant=system --llvm-config=llvm-config-3.9
```

`--llvm-config` will override `--bundled-clang`

Other bundled versions:

```bash
./waf configure --variant=clang5 --bundled-clang=5.0.1
```

5.0.0 is not recommended because a bug (bogus unterminated `#if` errors) was introduced before 5.0.0 and the fix https://reviews.llvm.org/D37700 is not included in the 5.0.0 release.

If you build clang+llvm from source, you may use this command to link cquery with locally built clang+llvm:
```zsh
CXXFLAGS="-g -I$HOME/Dev/llvm/tools/clang/include" ./waf configure --variant=my-clang --use-system-clang --llvm-config=$HOME/Dev/llvm/build/bin/llvm-config
```

## Windows

It is recommended to use Windows 10 (build >= 14972) and enable Developer Mode, as the build script will create several symbolic links during the build process. If creating symbolic link is not possible (most possibly due to lacking privilege), it will do a copy instead. 

Install [Visual Studio 2017 Build Tools](https://www.visualstudio.com/downloads/#build-tools-for-visual-studio-2017), 
Python and 7-Zip. `7z.exe` is expected to be in PATH. You may then simply:

``` batch
python waf configure
python waf build
```

`waf install` is not possible on Windows, instead you could simply copy `build\release\bin\*`.

To use system clang:
``` batch
python waf configure --use-system-clang --clang-prefix "C:\Program Files\LLVM\"
```

## Clang C++ API

```c++
#include "clang-c/*.h"  // clang C API
#include "clang/**/*.h"    // clang C++ API
#include "CXTranslationUnit.h"    // implementation of clang C API
```

`CXTranslationUnit.h` and other `.h` files in `clang/tools/libclang/` supplement `clang-c/*.h` but are themselves not published in bundled clang+llvm. These `libclang/*.h` are stable and a copy of them from clang source tree is checked into `libclang/`.

To use clang C++ API, pass `--use-clang-cxx` to waf. Also note that `typeid()` is incompatible with `-fno-rtti` (which is required when linking against LLVM C++ libraries). See https://github.com/emilk/loguru/pull/48

Debug:
```zsh
CXXFLAGS='-std=c++11 -fno-rtti -D_GLIBCXX_USE_CXX11_ABI=0 -g' ./waf configure --variant=cxx-debug --bundled-clang=5.0.1 --use-clang-cxx
```

Release:
```zsh
CXXFLAGS='-std=c++11 -fno-rtti -D_GLIBCXX_USE_CXX11_ABI=0 -g -O3' ./waf configure --variant=cxx-release --bundled-clang=5.0.1 --use-clang-cxx
```

Set `LDFLAGS=-fuse-ld={gold,lld}` to use gold/lld which speeds up the linking time.

`-D_GLIBCXX_USE_CXX11_ABI=0` is specified because otherwise you may get linker errors about undefined references to symbols that involve types in the `std::__cxx11` namespace or the tag `[abi:cxx11]`. If your system clang or bundled clang+llvm happens to use C++11 ABI, you should remove the option.

## Clang from Nix Package Manager

Nix provides the latest clang and llvm binary packages. It's another package manager you can install clang from, other than your distro.

First, create a nix environment. This step is necessary because this will setup clang with appropriate link paths.

```
nix-shell -p llvm_5 -p clang_5
```

This will enter new shell, and then you need to

```
unset CXX
```

This is because nix always set `CXX` to `g++` and this can confuse Waf on which C++ compiler to use. Next, you are ready to configure and compile:

```
./waf configure --use-system-clang --clang-prefix=<clang path from nix package> --llvm-config= 
./waf build
```

Notice the `llvm-config=` is necessary because llvm and clang paths are different in nix.
