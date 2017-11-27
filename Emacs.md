# Emacs

Build `build/app` first.

```bash
$ ./waf configure
$ ./waf build
```

Put `emacs/` to your `load-path` and evaluate:

```elisp
(require 'cquery)
(setq cquery-resource-dir (expand-file-name "~/your/cquery/clang_resource_dir/"))
```

Call `(lsp-cquery-enable)` in your `c++-mode` buffers.
