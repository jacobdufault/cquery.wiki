## Generate `compile_commands.json`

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
ninja -t compdb rule_names... > compile_commands.json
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

## Editor configuration

* [[Emacs]]
* Vim and Neovim: <https://github.com/autozimu/LanguageClient-neovim/wiki/cquery>
* Visual Studio Code

## Diagnostics

Dump JSON requests and responses:

```zsh
sudo sysdig -As999 --unbuffered -p '%evt.type %evt.buffer' "proc.pid=$(pgrep -fn build/app) and fd.type=pipe" | egrep -v '^Content|^$'
```

Passing the option `--log-stdin-stdout-to-stderr`.