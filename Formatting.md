Source: <https://github.com/jacobdufault/cquery/blob/master/src/messages/text_document_formatting.cc>

[[Build#clang-c-api]] Build cquery with Clang C++ API to use `textDocument/formatting`.

The implementation currently uses Chromium coding style with supplied `FormattingOptions` setting from the request.

## Emacs

`M-x lsp-format-buffer`

## LanguageClient-neovim

`:call LanguageClient_formatting()`
