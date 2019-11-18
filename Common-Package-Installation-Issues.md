# Common Package Installation Issues

This page is to keep track of frequent user pitfalls when using pipx to install a package, and can be promoted to a link from the README eventually.

## Contents

* [Different name on pypi than elsewhere](#Different-name-on-pypi-than-elsewhere)
* [Only python packages may be installed using pipx](#Only-python-packages-may-be-installed-using-pipx)

## Different name on pypi than elsewhere
When attempting to install a python package with a particular binary, remember that the project name or the binary name may be different than the package name on [PyPI](https://pypi.org/).  `pipx` needs the [PyPI](https://pypi.org/) name if no `--spec` option is given.

__Example__

The project and binary named "ranger" (https://github.com/ranger/ranger) is specified on [PyPI](https://pypi.org/) as "ranger-fm".  To install using pipx use:
```
$ pipx install ranger-fm
  installed package ranger-fm 1.9.2, Python 3.7.5
  These apps are now globally available
    - ranger
    - rifle
done! ✨ 🌟 ✨
```

## Only python packages may be installed using pipx
pipx can only install python packages.  If it can be found on [PyPI](https://pypi.org/) it is a package.  Otherwise, if the repository you're installing from has a file called `setup.py` it is most likely a python package.

__Example__

https://github.com/jarun/googler is **NOT** a python package.  As of Nov. 18, 2019, it has no `setup.py` file in its repository.