
[Guillaume Papin(@Scarcasm)](https://github.com/sarcasm) has [a thorough article about compilation databases](https://sarcasm.github.io/notes/dev/compilation-database.html).

### [CMake](https://cmake.org/)

```zsh
% mkdir build
% (cd build; cmake -DCMAKE_EXPORT_COMPILE_COMMANDS=YES ..)
% ln -s build/compile_commands.json
```

### [Build EAR](https://github.com/rizsotto/Bear)

Bear is a tool that generates a compilation database for clang tooling. It can be used for any project based on `Makefile`.

```zsh
bear make
# generates compile_commands.json
```

### [Ninja](https://ninja-build.org/)

```zsh
# Format: ninja -t compdb rule_names... > compile_commands.json
ninja -C out/Release -t compdb cxx cc > compile_commands.json
```

### [Waf](https://waf.io/)

Load the `clang_compilation_database` tool in your wscript:

```python
def configure(conf):
    conf.load('clang_compilation_database')
```
```
./waf configure build
ln -s build/compile_commands.json
```

## Examples

### Linux kernel

```zsh
wget 'https://git.archlinux.org/svntogit/packages.git/plain/trunk/config?h=packages/linux' -O .config
yes '' | make config
bear make -j bzImage modules
```

## Misc

`compile_commands.json` should reside in the project root because Emacs/VSCode plugins use it to indicate the project root, which will be used to initialize `InitializeParams.rootUri`.