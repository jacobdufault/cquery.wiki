# Debugging

- main() has a few lines of code that will cause cquery server binary to sleep for 5-10 seconds; uncomment them and use your debugger's attach to process feature

# Build/Test cycle

```
$ ./waf ; ./build/${variant}/bin/cquery --test-unit --test-index
```

# Extension Development / In-Editor Testing

VSCode has `Reload Window` command which makes it pretty quick to restart cquery.

The preference `"cquery.launch.autoRestart": false` will prevent cquery binary from automatically restarting if it crashes.