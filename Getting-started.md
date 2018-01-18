# Getting started

1. Build the language server `build/release/bin/cquery`
2. Install editor plugin [[Editor configuration]]
3. Project setup: generate `compile_commands.json` or `.cquery` (only for simple projects)
4. Open a C/C++/ObjC source file and activate the editor plugin

### Build the language server

```zsh
% git clone https://github.com/jacobdufault/cquery --single-branch --depth=1
% cd cquery
% git submodule update --init
% ./waf configure && ./waf build      # https://github.com/jacobdufault/cquery/wiki/Build
# Built an executable build/release/bin/cquery
```

[[Build]] has more build instructions.

Arch Linux users may use [aur/cquery-git](https://aur.archlinux.org/packages/cquery-git) or prebuilt binary [archlinuxcn/cquery-git](https://github.com/archlinuxcn/repo/tree/master/cquery-git)

Install [[LSP clients|Editor-configuration]] in your editor and configure it to use cquery for C/C++/Objective-C

### Project setup

#### [[compile_commands.json]] (Best)

Remember to copy/symlink it to the project root.

#### `.cquery`

If for whatever reason you cannot generate a `compile_commands.json` file, you
can add the flags to a file called `.cquery` located in the top-level
workspace directory.

Each argument in that file is separated by a newline. Lines starting with `#`
are skipped. The first line can optionally be the path to the intended compiler,
which can help if the standard library paths are relative to the binary.
Here's an example:

```
# Driver
clang++

# Language
-xc++
-std=c++11

# Includes
-I/work/cquery/third_party
```


### libclang: crash detected during indexing TU

If you come across libclang crash (https://github.com/jacobdufault/cquery/issues/219)
```
libclang: crash detected during indexing TU
2018-01-02 18:08:12.301 (   3.261s) [indexer4        ]             indexer.cc:1890  WARN| Indexing /home/nr/dev/projects/cxx/test/src/test.cpp failed with errno=1
```

Please patch your `libclang.so.5.0` (`--bundled-clang=5.0.1`) or `libclang.so.4.0` (--bundled-clang=4.0.0`) with the following commands:

```zsh
% printf '\x4d' | dd of=build/release/lib/clang+llvm-5.0.1-x86_64-linux-gnu-ubuntu-14.04/lib/libclang.so.5.0 obs=1 seek=$[0x47aece] conv=notrunc
% printf '\x4d' | dd of=build/release/lib/clang+llvm-4.0.0-x86_64-linux-gnu-ubuntu-14.04/lib/libclang.so.4.0 obs=1 seek=$[0x4172b5] conv=notrunc
```