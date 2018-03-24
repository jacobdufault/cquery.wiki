## >>>> [[Getting started]] (CLICK HERE) <<<<

## [[Build (Waf)]] or [[Build (CMake)]]

For more build instructions. And how to build on Windows, FreeBSD, OpenIndiana!

## [[compile_commands.json]]

To tell cquery how to find the source tree in your project, you may create either `.cquery` or `compile_commands.json` in your project root. `.cquery` is easy and useful for simple projects. `compile_commands.json` allows for explicit specification of compilation command line for each source file.

## [[Editor configuration]]

You need to set up a language client for your editor to use definition/reference/hover/... and for some advanced cquery features some extension is needed.

## [[Initialization options]]

Customization of cquery, e.g. indexing comments, using msgpack for cache files.

## [[Formatting]]

Some issues introduce diagnostic methods:

* https://github.com/jacobdufault/cquery/issues/192 `clang_toggleCrashRecovery(0)` before `clang_indexTranslationUnit` to disable crash recovery and get the stack trace from a debugger.

## Contributing

Use a debug build `LDFLAGS=-fuse-ld=gold ./waf configure --variant=debug`

Compile with `./waf --variant=debug`

```
# Run doctest tests
build/debug/bin/cquery --test-unit
# Run index tests (index_tests/**)
build/debug/bin/cquery --test-index
```

Some tips for [[Debugging]]