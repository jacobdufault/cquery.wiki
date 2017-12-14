# Emacs

Build `build/app` first.

```bash
$ ./waf configure
$ ./waf build
```

Put `emacs/` to your `load-path` and evaluate:

```elisp
;; the primitive way:
(add-to-list 'load-path "~/your/cquery/emacs")
(require 'cquery)

;; or the use-package way:
(use-package cquery
  :load-path
  "~/your/cquery/emacs"
  :config
  ;; put your config here
  (setq cquery-executable ".../bin/cquery"))

```

Call `(lsp-cquery-enable)` in your `c++-mode` buffers.

`cquery` tries to find the suitable clang resource directory for you. If the heuristics does not work, you can specify one:
```elisp
(setq cquery-resource-dir (expand-file-name "~/your/cquery/clang_resource_dir/"))
```
