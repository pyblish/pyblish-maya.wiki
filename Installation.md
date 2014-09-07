[[/images/maya-banner.jpg]]

This guide is about installing the developer version of Pyblish, and how to get it up and running with the integration for Autodesk Maya.

Before we start, here's what you'll need:

- [Pyblish][]
- Autodesk Maya 2014 or newer
- Git

[Pyblish]: https://github.com/abstractfactory/pyblish/wiki/installing

### Installing Pyblish for Maya

As before, via the command-line, either stay in the same directory as before, or browse to where you'd like to install the Maya integration and run:

```bash
$ git clone https://github.com/abstractfactory/pyblish-maya.git
```

And again, append this path to your PYTHONPATH as well. In addition, append the inner directory `pythonpath` as well. This is what will append a file-menu item to your Maya File menu so that you can publish.

```bash
# For example
$ setx PYTHONPATH=%PYTHONPATH%;c:/github/pyblish-maya
$ setx PYTHONPATH=%PYTHONPATH%;c:/github/pyblish-maya/pyblish_maya/pythonpath
```

### [[Next - Making your first Publish >>>|making-your-first-publish]]