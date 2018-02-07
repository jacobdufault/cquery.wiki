### Outline

1. Build cquery / prebuilt binary (below)
2. Setup your editor [[Editor configuration]]
3. Project setup: generate `compile_commands.json` or `.cquery`

### Build the language server

Detailed instructions at [[Build]].

```bash
$ git clone https://github.com/jacobdufault/cquery --single-branch --depth=1
$ cd cquery
# If syncing, only the following steps are needed.
$ git submodule update --init
$ ./waf configure   # --variant=debug if you want to report issues.
$ ./waf build       # --variant=debug . Yes, it is duplicated here
```

The executable is at `build/release/bin/cquery`.

There are also prebuilt binaries on <https://github.com/cquery-project/cquery/releases>. "Source code" tarballs do not include submodules and do not build by themselves.

If you come across crashes, **please [[build with --variant=debug|Build]] and report issues with detailed stack trace**.

### Project setup

#### [[compile_commands.json]] (Best)

Remember to copy/symlink it to the project root.

#### `.cquery`

If `compile_commands.json` is difficult to create, create a file named `.cquery` located in the project root. cquery recursively finds source files and indexes them. They are indexed with the same set of options, thus may not work for not-so-trivial projects. If the project mixes C/C++ source files, this also may not work well.

Example `.cquery`:

```
# Driver
clang++

# Language
-xc++
-std=c++11

# Includes
-I/work/cquery/third_party
```

### Misc

Arch Linux users may use [aur/cquery-git](https://aur.archlinux.org/packages/cquery-git) or prebuilt binary [archlinuxcn/cquery-git](https://github.com/archlinuxcn/repo/tree/master/cquery-git)