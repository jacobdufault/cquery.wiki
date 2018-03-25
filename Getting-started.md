### Outline

1. Build cquery / prebuilt binary (below)
2. Setup your editor [[Editor configuration]]
3. Project setup: generate `compile_commands.json` or `.cquery`

### Build the language server

Detailed instructions at [[Build (Waf)]] and [[Build (CMake)]].

```bash
1 $ git clone https://github.com/cquery-project/cquery --single-branch --depth=1
2 $ cd cquery
3 $ git submodule update --init && ./waf configure build # --variant=debug if you want to report issues.
```

If syncing, only `3` needs to be rerun.

The executable is at `build/release/bin/cquery`.

There are also prebuilt binaries on <https://github.com/cquery-project/cquery/releases>. "Source code" tarballs do not include submodules and do not build by themselves.

If you come across crashes, **please [[build with --variant=debug|Build (Waf)]] and report issues with detailed stack trace**.

### Project setup

#### [[compile_commands.json]] (Best)

Remember to copy/symlink it to the project root.

#### `.cquery`

Another way is to create a file named `.cquery` located in the project root. cquery recursively finds source files and indexes them. `.cquery` can also exist in subdirectories which will affect the options in its subtree. *Notice* If you use emacs-cquery, read the document of `cquery-project-root-matchers` to locate the project root correctly.

If `%clang` is used, it expands to `clang/clang++` according to the extension name. Prefix options with `%c ` or `%cpp ` to make it specific to C or C++.

Example `.cquery`:

```
%clang
%c -std=gnu11
%cpp -std=gnu++14
-pthread

# Includes
-I/work/cquery/third_party
-I/work/cquery/another_third_party
# -I space_is_not_allowed
```
Note:
`.cquery` does not do `word` splitting or `command` substitution for you,
you cannot use `` `command` `` or space-separated arguments like `%cpp -std=gnu++14 -pthread`

### Prebuilt packages

* Arch Linux: [aur/cquery-git](https://aur.archlinux.org/packages/cquery-git) or prebuilt binary [archlinuxcn/cquery-git](https://github.com/archlinuxcn/repo/tree/master/cquery-git)
* FreeBSD: https://www.freshports.org/devel/cquery
* Mac OS X: [Homebrew Formula](https://github.com/twlz0ne/homebrew-cquery/blob/master/Formula/cquery.rb)

### Windows

cquery will automatically add these flags on windows: `-fms-extensions`, `-fms-compatibility`, and `-fdelayed-template-parsing`. This may cause issues if you are cross compiling; pass `-fno-ms-extensions`, `-fno-ms-compatibility`, and `-fno-delayed-template-parsing` to disable them. One way to do this is with the [[ Initialization Options ]]