# Getting started

```zsh
% git clone https://github.com/jacobdufault/cquery --single-branch
% cd cquery
% ./waf configure && ./waf build      # https://github.com/jacobdufault/cquery/wiki/Build
# Built an executable build/release/bin/cquery
```

Install [[LSP clients|Editor-configuration]] in your editor and configure it to use cquery for C/C++/Objective-C

Generate [[compile_commands.json]] for your project and copy/symlink it to the project root.

Open a C/C++/Objective-C source file with your editor