# GNU Emacs

Build `build/app` first.

Put `emacs/` to your `load-path` and evaluate:

```elisp
(require 'lsp-cquery)
(setq cquery/root-dir (expand-file-name "~/your/cquery/"))
```

Call `(lsp-cquery-enable)` in your `c++-mode` buffers.
