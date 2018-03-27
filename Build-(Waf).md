There are mainly four sets of command line options of `./waf configure`:

* Environment variable `CXX` or `--check-cxx-compiler=clang++` to choose the compiler. Usually not needed. If GCC is selected, its version must >= 4.9.0
* `--variant=release`: what `CXXFLAGS` is used to build cquery source files
* `--bundled-clang=5.0.1`: bundled clang version. **Downloading clang+llvm from releases.llvm.org is the default.**
* `--llvm-config=llvm-config`: overrides `--bundle-clang`. **Use system clang**. `--clang-prefix` is useful if the clang path is different from that of llvm libs (e.g. Nix) (Note: for the moment, --clang-prefix doesn't work on Windows)

## Build [released versions](https://github.com/cquery-project/cquery/releases)

If you want to build a released version, you need to clone Git submodules manually because GitHub Releases do not include source code of submodules. For each module in `.gitmodules`:

```zsh
git clone https://github.com/miloyip/rapidjson third_party/rapidjson
```

This command lists the clone commands:
```zsh
awk -vRS='[' -F'\n' '$2{gsub("url = ","",$3); gsub("path = ","",$2); print "git clone "$3 $2}' .gitmodules
```

## Build scripts and prebuilt binary

There are build scripts or prebuilt binary for some platforms

* Arch Linux: Source: [aur/cquery](https://aur.archlinux.org/packages/cquery/) [aur/cquery-git](https://aur.archlinux.org/packages/cquery-git/), Binary: `archlinuxcn/cquery` `archlinuxcn/cquery-git`
* FreeBSD: 
* Mac OS X: [Homebrew Formula](https://github.com/twlz0ne/homebrew-cquery/blob/master/Formula/cquery.rb)

## Variants (debug/release/...)

### Default (`--variant=release`)

This should meet most users' need. It adds `-O3` to `CXXFLAGS`.

```bash
$ ./waf configure --prefix ~/.local/stow/cquery  # --prefix is optional, it specifies install directory
$ ./waf build    # -g -O3, built build/release/bin/cquery
$ ./waf install  # optional, copies the executable to $PREFIX/bin/cquery
```

The variant name can be arbitrarily specified. If `'release'` is a substring of the variant, optimization flags will be added.

### Debug (`--variant=debug`)

**Please use this to report issues**

Use this setting if you want to use gdb/lldb to debug cquery. Optimization flags are not enabled just because `'release'` is not a substring of the variant name.

```bash
$ ./waf configure --variant=debug
$ ./waf build --variant=debug  # -g -O0, built build/debug/bin/cquery
```

### Address sanitizer (`--variant=asan`)

If you want to see if there is memory error or undefined behavior. `--variant=asan-release` enables `-O` instead of `-O3`.

```bash
$ ./waf configure --variant=asan
$ ./waf build --variant=asan  # -g -fsanitize=address,undefined, built build/asan/bin/cquery
```

### Custom (`CXXFLAGS=... ./waf configure --variant=custom`)

When `'release'` `'asan'` occur as substrings in the variant name, they will add extra CXXFLAGS. Specify `CXXFLAGS` and use a different variant name if you want to fully customize `CXXFLAGS`.

## System clang (`--llvm-config=llvm-config`)

Default build uses bundled clang+llvm from <https://releases.llvm.org/>. If you want to use system clang, or clang built from source, specify `--llvm-config`:

```bash
# Specify `llvm-config-3.9` for /usr/bin/llvm-config-3.9
./waf configure --variant=system --llvm-config=llvm-config-3.9
# Full path /usr/bin/llvm-config 
./waf configure --variant=system --llvm-config=/usr/bin/llvm-config
```

`--llvm-config` overrides `--bundled-clang`.

If you build clang+llvm from source:
```zsh
mkdir -p build/release
cd build/release
cmake -G Ninja -DCMAKE_BUILD_TYPE=Release -DCMAKE_EXPORT_COMPILE_COMMANDS=On -DSYSTEM_CLANG=On -DCMAKE_PREFIX_PATH="$HOME/Dev/llvm/release;$HOME/Dev/llvm/tools/clang" ../..
# CXXFLAGS="-g -I$HOME/Dev/llvm/tools/clang/include" ./waf configure --variant=my-clang --llvm-config=$HOME/Dev/llvm/build/bin/llvm-config
```

Other bundled versions of clang+llvm:

```bash
./waf configure --variant=clang4 --bundled-clang=4.0.0
```

## ``undefined reference to `__atomic_load_8'``

You need to install packages containing `libatomic.so` (e.g. libatomic-ops-dev on Debian, libatomic-devel on RHEL).
```zsh
LDFLAGS=-latomic ./waf configure
```
## Ubuntu 14.04

From https://github.com/cquery-project/cquery/issues/518

```
CXX="`pwd`/build/clang+llvm-6.0.0-x86_64-linux-gnu-ubuntu-14.04/bin/clang++" \
CXXFLAGS="-stdlib=libc++"  \
LDFLAGS="-lc++"  \
./waf configure \
--llvm-config=`pwd`/build/clang+llvm-6.0.0-x86_64-linux-gnu-ubuntu-14.04/bin/llvm-config build
```

## Windows

It is recommended to use Windows 10 (build >= 14972) and enable Developer Mode, as the build script will create several symbolic links during the build process. If creating symbolic link is not possible (most possibly due to lacking privilege), it will do a copy instead. 

To correctly build `cquery.exe` on Windows, you need to install [Visual Studio 2017 Build Tools](https://www.visualstudio.com/downloads/#build-tools-for-visual-studio-2017), 
[Python 3](https://www.python.org/downloads/) and [7-Zip](http://www.7-zip.org/). 

**Important** `7z.exe` must to be in the current shell `%PATH%` variable, as well as `Visual Studio` and `Python` binaries. Then, you may simply run these commands:

``` batch
python waf configure
python waf build
```

Note: Running
`waf install` is not possible on Windows, instead you should simply copy `build\release\bin\*` files.

If you would like to use your own installed `clang` compiler, instead of running `python wad configure` you should run:
``` batch
python waf configure --clang-prefix "C:\Program Files\LLVM\"
python waf build
```

### MSYS2

You can also build with Clang from [MSYS2](http://www.msys2.org/) on Windows. Start the _MSYS2 MinGW 64-bit_ shell and install Clang and Python 3:

```
pacman -S --needed --noconfirm mingw-w64-x86_64-clang python
```

Then you can build cquery using:

```
git submodule update --init
cd third_party/loguru
git checkout master
cd -
CXXFLAGS=-g /usr/bin/python waf configure build --llvm-config llvm-config
```

Overriding `CXXFLAGS` is currently needed to remove `-Werror`, since [loguru](https://github.com/emilk/loguru) emits a warning about missing signal handlers on Windows.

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
./waf configure --clang-prefix=<clang path from nix package> --llvm-config= 
./waf build
```

Notice the `llvm-config=` is necessary because llvm and clang paths are different in nix.
