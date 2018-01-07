# Debugging

- main() has a few lines of code that will cause cquery server binary to sleep for 5-10 seconds; uncomment them and use your debugger's attach to process feature

# Build/Test cycle

```
$ ./waf ; ./build/${variant}/bin/cquery --test-unit --test-index
```

# Extension Development / In-Editor Testing

VSCode has `Reload Window` command which makes it pretty quick to restart cquery.

The preference `"cquery.launch.autoRestart": false` will prevent cquery binary from automatically restarting if it crashes.

# Common issues

## Crashing in `Reflect` when parsing JSON

Issues: [#247](https://github.com/jacobdufault/cquery/issues/247) and [#185](https://github.com/jacobdufault/cquery/issues/185).

Problem: the LSP client is not strictly conforming to the spec e.g. passing `null` instead of `do-no-exists` for optional objects, making `cquery` crash.

Solution: report this to the corresponding LSP client.