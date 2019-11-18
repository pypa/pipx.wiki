# Common Package Installation Issues

This page is to keep track of frequent user pitfalls when using pipx to install a package, and can be promoted to a link from the README eventually.

## Different name on pypi than elsewhere
When attempting to install a python package with a particular binary, remember that the project name or the binary name may be different than the package name on http://pypi.org/.  `pipx` needs the pypi name if no `--spec` option is given.

### Example
The project and binary named "ranger" (https://github.com/ranger/ranger) is specified on https://pypi.org/ as "ranger-fm".  To install using pipx use:
```
pipx install ranger-fm
```