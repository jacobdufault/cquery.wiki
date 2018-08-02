## Overview

cquery can be customized. Typically these options go through the [initialize](https://microsoft.github.io/language-server-protocol/specification#initialize) request, but clients frequently do not expose this customization knob. As a result, cquery provides `cquery --init ...`.

For a list and description of all options, see [src/config.h](https://github.com/cquery-project/cquery/blob/master/src/config.h).

## Usage Examples

Here are some examples for how to use the `--init` command line parameter:

**Command line**
```sh
cquery --init='{"index": {"comments": 2}}'
```
Single quotes are used to escape words in bash/zsh.

**Visual Studio Code**
```json
"cquery.launch.args": ["--init={\"index\": {\"comments\": 2}}"]
```

**Emacs**

```elisp
(setq cquery-extra-init-params
    '(:index (:comments 2) :cacheFormat "msgpack"))

(setq cquery-extra-init-params
    '(:extraClangArguments ("--driver-mode=cl"))
```

**Shell Script**

`$ cat ~/path/start_cquery.sh`
```sh
#!/usr/bin/env sh
cquery --log-file /tmp/cquery_log.txt --init='{
  "cacheDirectory": "/work/cquery-cache/chrome/",
  "progressReportFrequencyMs": -1
}'
```