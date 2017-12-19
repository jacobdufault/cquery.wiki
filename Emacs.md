# Emacs

Build `build/app` first.

```bash
$ ./waf configure --prefix=$PREFIX
$ ./waf build
# If you want to install cquery to $PREFIX
$ ./waf install
```

Put `emacs/` to your `load-path` and evaluate:

```elisp
;; The primitive way:
(add-to-list 'load-path "/path/to/cquery/emacs")
(require 'cquery)

;; Or the use-package way:
(use-package cquery
  :load-path
  "/path/to/cquery/emacs"
  :config
  ;; put your config here
  (setq cquery-executable "/path/to/cquery_install_prefix/bin/cquery"))

```

Call `(lsp-cquery-enable)` in your `c-mode/c++-mode/objc-mode` buffers.

`cquery` tries to find the suitable clang resource directory for you. If the heuristics does not work, you can specify one:
```elisp
(setq cquery-resource-dir (expand-file-name "/path/to/cquery/clang_resource_dir/"))
```
