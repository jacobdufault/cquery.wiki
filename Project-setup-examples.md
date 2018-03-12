## `.cquery`

### Include paths

`include/a.h`:

```c
int bad;
```

`a.cc`:

```
int main(){return bad;}
```

`.cquery`:

%clang
%cpp -std=gnu++14
-Iinclude
cquery will save a file in cacheDirectory: jq . < /tmp/cquery/@tmp@c/a.cc.json

```
15
{
  "last_modification_time": 1520737513,
  "language": 1,
  "import_file": "/tmp/c/a.cc",
  "args": [
    "clang++",
    "-working-directory=/tmp/c",
    "-std=gnu++14",
    "-Iinclude",
    "/tmp/c/a.cc",
    "-resource-dir=/home/maskray/Dev/Util/cquery/build/debug/lib/clang+llvm-6.0.0-x86_64-linux-gnu-ubuntu-14.04/lib/clang/6.0.0",
    "-Wno-unknown-warning-option",
    "-fparse-all-comments"
  ],
  "includes": [
    {
      "line": 0,
      "resolved_path": "/tmp/c/include/a.h"
    }
  ],
  "dependencies": [
    "/tmp/c/include/a.h"
  ],
  ...
```