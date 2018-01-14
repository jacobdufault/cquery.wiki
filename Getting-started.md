# Getting started

Building from source:

```zsh
% git clone https://github.com/jacobdufault/cquery --single-branch --depth=1
% cd cquery
% git submodule update --init
% ./waf configure && ./waf build      # https://github.com/jacobdufault/cquery/wiki/Build
# Built an executable build/release/bin/cquery
```

Arch Linux: [aur/cquery-git](https://aur.archlinux.org/packages/cquery-git) or prebuilt binary [archlinuxcn/cquery-git](https://github.com/archlinuxcn/repo/tree/master/cquery-git)

Install [[LSP clients|Editor-configuration]] in your editor and configure it to use cquery for C/C++/Objective-C

Generate [[compile_commands.json]] for your project and copy/symlink it to the project root.

Open a C/C++/Objective-C source file with your editor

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