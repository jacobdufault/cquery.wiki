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

Besides `xref-find-definitions` `xref-find-references` `xref-find-apropos`, you may find the following cquery extensions useful:
```elisp
(cquery-xref-find-locations-with-position "$cquery/base")
(cquery-xref-find-locations-with-position "$cquery/callers")
(cquery-xref-find-locations-with-position "$cquery/derived")
```


Check https://github.com/emacs-lsp/lsp-ui for a supplement of lsp-mode. It provides some higher level UI features.
![](https://ptpb.pw/-T3E.jpg)

```elisp
    (setq lsp-ui-doc-include-signature nil)  ; don't include type signature in the child frame
    (setq lsp-ui-sideline-show-symbol nil)  ; don't show symbol on the right of info
```