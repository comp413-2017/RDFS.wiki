## Overview

The linter ensures that code conforms to proper style standards. RDFS conforms to the [Google C++ Style Guide](https://google.github.io/styleguide/cppguide.html). RDFS uses [`cpplint`](https://github.com/cpplint/cpplint) to automate code style checks.

Installing CPPLint:

```bash
$ sudo pip install cpplint==1.3.0
```
```bash
# or install it into a virtualenv:
$ virtualenv env
$ source env/bin/activate
$ pip install cpplint==1.3.0
```
Running the linter:
```bash
$ ./.ci/test/lint.sh
# lint.sh will exit nonzero if there are any lint errors
```
```bash
# or on a single file or directory:
# note that invoking cpplint directly will not respect any ignored rules in lint.sh
$ cpplint <file>
$ cpplint --recursive <directory>
```

* Enable the CLion CppLint plugin
  * Preferences > Plugins > search repositories for "CLion-cpplint"
  * Preferences > other settings > cpplint option
    * On terminal in virtualenv: 
      * copy `which python` output to "python path" in CLion
      * copy `which cpplint` output to cpplint.py path in CLion

## Ignored lint rules

There is a small number of [ignored lint rules](https://github.com/comp413-2017/RDFS/blob/7387c717b126e09f40d8eb2024805b5969ad31c0/.ci/test/lint.sh#L5), which are incompatible with the legacy code structure of RDFS 1.0.

In general, you should make a best-effort attempt to fix all reported lint errors. Do not simply add it to the list of ignored rules, as this entirely defeats the purpose of a linter. **If absolutely necessary,** you may add a rule to the list of ignored rules. Please tag a reviewer that appears in the blame [here](https://github.com/comp413-2017/RDFS/blame/develop/.ci/test/lint.sh) before merging such a change.

## Adding new source directories

If you add a new source directory to RDFS, you will need to tell the linter about its existence. Namely, you will need to add it to [`SOURCE_DIRECTORIES`](https://github.com/comp413-2017/RDFS/blob/7387c717b126e09f40d8eb2024805b5969ad31c0/.ci/test/lint.sh#L6) in `lint.sh`. Please tag a reviewer that appears in the blame [here](https://github.com/comp413-2017/RDFS/blame/develop/.ci/test/lint.sh) before merging such a change.

## Enable the CLion CppLint plugin
  * Preferences > Plugins > search repositories for "CLion-cpplint"
  * Preferences > other settings > cpplint option
    * On terminal in virtualenv: 
      * copy `which python` output to "python path" in CLion
      * copy `which cpplint` output to cpplint.py path in CLion