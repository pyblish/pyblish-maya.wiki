![](http://www.tfw2005.com/resources/attach/7/2/7/9/9/habee1_1275249355.jpg)

# Configuring Pyblish

Besides being completely driven by plug-in, Pyblish also provides options to be configured further. Primarily in the form of exposing the various plug-ins to your various circumstances, such as some only being available from within one project and not others to being available to everyone throughout your organisation. You can do those things, let's find out how.

### Custom paths

The most important aspect of configuration is how you expose your plugins to your pipeline. As mentioned in [[the previous tutorial|Creating-Your-First-Plugin]], paths have three levels of configuration, each with its own benefits and disadvantages.

- [Via Python](#custom-paths-via-python)
- [Via the PYBLISHPLUGINPATH](#via-the-environment-variable)
- [Via configuration](#via-configuration)

#### Custom paths via python

Exposing plugins via Python is known as *registering paths* and can be done like this:

```python
>>> import pyblish.backend.plugin
>>> pyblish.backend.plugin.register_plugin_path(r'c:\my_path')
```

You can manipulate the paths further with the following functions:

```python
>>> pyblish.backend.plugin.deregister_plugin_path(r'c:\my_path')
>>> pyblish.backend.plugin.deregister_all()
```

To inspect which paths are currently registered, you can use this:

```python
>>> pyblish.backend.plugin.registered_paths
['c:\my_path']
```

To inspect ALL paths exposed to Pyblish, including those added via PUBLISHPLUGINPATH and configuration, you can use this:

```python
>>> pyblish.backend.plugin.plugin_paths()
['c:\my_path', 'c:\my_configured_path', 'c:\my_environment_path']
```

This is can be great for debugging if you ever get lost in the midst of paths. You can also inspect configured paths individually:

```python
>>> pyblish.backend.config
>>> pyblish.backend.config.paths
['c:\my_configured_path']
>>> import os
>>> os.environ['PYBLISHPLUGINPATH']
'c:\my_environment_path'
```

#### Custom paths via configuration

But how do you actually add paths via configuration? If you head into the Python package, typically located here:

```
c:\Python27\Lib\site-packages\pyblish
```

And look within your `\backend` directory for a `config.yaml`. This file contains everything that can be configured about the internals of Pyblish, including plugin paths.

**config.yaml**

```yaml

# Path template for commits. Available variables:
#   pyblish: Absolute path to the main Pyblish package
#   prefix: References "prefix" above
#   date: Date at which publishing was initiated
#   family: Family of current instance
#   instance: Name of current instance
#   user: Currently logged on user
#
# Note: Forward-slash will be substituted with OS-separator.
#   E.g. on Windows that is \ and OSX is /
commit_template: "{prefix}/{date}/{family}/{instance}"

# You can add to this list with paths to your custom plugins.
paths: 
    - "{pyblish}/plugins"

# Or your can append paths to the environment variable.
paths_environment_variable: PYBLISHPLUGINPATH
```