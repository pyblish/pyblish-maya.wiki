[[/images/maya-banner.jpg]]

This guide is about installing the developer version of Pyblish, and how to get it up and running with the integration for Autodesk Maya.

> Currently, Pyblish only works with Maya 2014 and upwards due to an implementation detail of Pyblish. We intend to get this sorted out so as to make Pyblish compatible with any Maya versions featuring support for Python.

### Installing Pyblish for Maya

```bash
# Pyblish for Maya is a regular Python package on PyPI
$ pip install pyblish-maya
```

```bash
# For example
$ setx PYTHONPATH=%PYTHONPATH%;c:/github/pyblish-maya
$ setx PYTHONPATH=%PYTHONPATH%;c:/github/pyblish-maya/pyblish_maya/pythonpath
```

### [[Next - Making your first Publish >>>|making-your-first-publish]]