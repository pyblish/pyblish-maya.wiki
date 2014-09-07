[[/images/maya-banner.jpg]]

This guide is about installing the developer version of Pyblish, and how to get it up and running with the integration for Autodesk Maya.

> Currently, Pyblish only works with Maya 2014 and upwards.

### Installing Pyblish for Maya

```bash
# Pyblish for Maya is a regular Python package on PyPI
$ pip install pyblish-maya
```

Until we've found a good way of including this next step into the installation via pip, there is one more thing you need to do before you can run Pyblish from within Maya. You'll need to add a path to a directory within the integration called "pythonpath" to your PYTHONPATH environment variable.

```bash
# For example
$ setx PYTHONPATH=%PYTHONPATH%;c:\Python27\Lib\site-packages\pyblish_maya\pythonpath
```

> For help with adding environment variables on Windows, see here:
http://www.computerhope.com/issues/ch000549.htm

### [[Making your first Publish >>>|making-your-first-publish]]