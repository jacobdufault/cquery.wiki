# Emacs

Build `build/app` first.

```bash
$ ./waf configure
$ ./waf build
```

Put `emacs/` to your `load-path` and evaluate:

```elisp
(require 'lsp-cquery)
(setq cquery/root-dir (expand-file-name "~/your/cquery/"))
```

Call `(lsp-cquery-enable)` in your `c++-mode` buffers.
