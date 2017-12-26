## Default (`--variant=release`)

This should meet most users' need.

```bash
$ ./waf configure --prefix ~/.local/stow/cquery  # --prefix is optional, it specifies install directory
$ ./waf build    # -g -O3, built build/release/bin/cquery
$ ./waf install  # optional, copies the executable to $PREFIX/bin/cquery
```

## Debug (`--variant=debug`)

Use this setting if you want to use gdb/lldb to debug cquery.

```bash
$ ./waf configure --variant=debug
$ ./waf build --variant=debug  # -g -O0, built build/debug/bin/cquery
```

GCC sometimes emits better debug information, pass `--check-cxx-compiler=g++` if you want to use `g++` instead of `clang++` to build cquery.

## Address sanitizer (`--variant=asan`)

If you want to see if there is memory error or undefined behavior.

```bash
$ ./waf configure --variant=asan
$ ./waf build --variant=asan  # -g -O -fsanitize=address,undefined, built build/asan/bin/cquery
```

## System clang instead of bundled `clang+llvm-*-*-*`

Default build (`--variant=release`) uses bundled clang+llvm from <https://releases.llvm.org/>. If you have clang installed on your system and do not want to see `build/release/lib/clang+llvm-*-x86_64-*/` installed to your PREFIX:

```bash
# If you have `llvm-config-3.9` in your $PATH
./waf configure --variant=system --use-system-clang --llvm-config=llvm-config-3.9
```

Other bundled versions:

```bash
./waf configure --variant=clang5 --bundled-clang=5.0.1
```

5.0.0 is not recommended because a bug (bogus unterminated `#if` errors) was introduced before 5.0.0 and the fix https://reviews.llvm.org/D37700 is not included in the 5.0.0 release.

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