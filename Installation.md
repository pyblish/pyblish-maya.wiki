[[/images/maya-banner.jpg]]

### Installing Pyblish for Maya

Pyblish depends on having PyQt5 installed for Python 2.7. See [here](https://github.com/pyqt/python-qt5/wiki/Installation) for instructions on how to install PyQt5.

```bash
$ pip install pyblish-maya
```

[Pyblish]: https://github.com/abstractfactory/pyblish/wiki/Installing

### Installing the integration into Maya

The next step is to expose the integration to Maya. For this, you've got two options.

1. Append a `userSetup.py` to your PYTHONPATH

 ```bash
# Typically, the integration is located here
c:\Python27\Lib\site-packages\pyblish_maya\pythonpath
```

 Append this path to your `PYTHONPATH`. See here for [help with modifying your environment][var]

2. Append to your own `userSetup.py`

 ```bash
# Typically located here:
C:\Users\marcus\Documents\maya\scripts
```

 Append the following

 ```python
import pyblish_maya
pyblish_maya.setup()
```

[var]: https://github.com/abstractfactory/pyblish/wiki/Adding-an-environment-variable

### Testing things out

The next time you open up Maya, look for an item in your `File` menu that reads "Publish". If you haven't got it, head over to the [[Troubleshooting|troubleshooting]] section and we'll get you sorted out.

### Conclusion

That's all there is to it! Let's go ahead and learn Pyblish by publishing something from Maya.

### [[Making your first publish >>>|making-your-first-publish]]