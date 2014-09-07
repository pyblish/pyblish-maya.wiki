> This guide assumes you've got a freshly installed version of Maya and that you haven't changed it's project directory.

By the end of this page, sir, *you* will have made your first publish. Just follow these steps one by one and we'll take you through how to make it happen.

# Create something

How about a cube.

1. In your `Create` menu
2. Click `Polygon Primitives`
3. Followed by `Cube`

Or type the following in your script editor.

```python
from maya import cmds
cmds.polyCube(name='myCube_GEO')
```

# Select it

*Select* is an important keyword in Pyblish. We'll get back to exactly what this means in more detail later, but for now all you need to know is that *selecting* in Pyblish means to specify what you would like to have published.

To select your cube, add it to a selection set.

1. In your `Create` menu
2. Click `Sets`
3. Followed by `Set`
4. Rename your set to "MyCube"

Or, type the following:

```python
cmds.sets(name='MyCube')
```

If you didn't have `myCube_GEO` selected when you created the set, make sure to add it to the set, either by dragging-and-dropping or by typing:

```python
cmds.sets('myCube_GEO', addElement='MyCube')
```

# Make it publishable

For Pyblish to know that *this* is what you would like to Publish, and nothing else, we need to tag the selection set. To tag it, add the following attributes and values.

```yaml
publishable (bool): True
family (string): "demo.model"
```

You can add it by going to your [Channel Box][chan].

1. In your `Edit` menu
2. Click `Add Attribute`
3. Type `publishable` as `Long name`
4. Click `Boolean` as `Data Type`
5. Hit `Add`
6. Type `family` as `Long name`
7. Click `String` as `Data Type`
8. Hit `OK`

Or type the following:

```python
selection = cmds.ls(sl=1)
cmds.addAttr('MyCube', at='boolean', longName='publishable')
cmds.addAttr('MyCube', dt='string', longName='family')
```

Next, fill in the values.

1. In your [Attribute Editor][attributeeditor]
2. Under `Extra Attributes`
3. Toggle `publishable` to True
4. Type `demo.model` in the `family` text box

Or type the following:

```python
cmds.setAttr('MyCube.publishable', True)
cmds.setAttr('MyCube.family', 'demo.model', type='string')
```

Now Pyblish will be able to distinguish between this set and any other set you might have.

# Publish

Ok, the final step is to perform the publish!

1. In your `File` menu
2. Click `Publish`

Or type the following:

```python
import pyblish.main
pyblish.main.publish_all()
```

If everything went as it should, you should see a message in your script editor.

```bash
pyblish.main: Finished successfully
```

# Dissection

Ok, let's back up a second and reflect on what happened.

You'll notice that you've now got a new folder in your project directory.

```bash
C:\Users\marcus\Documents\maya\projects\default\published
```

This is where Pyblish chose to store `MyCube` when you hit the Publish button.

[chan]: http://download.autodesk.com/global/docs/maya2014/en_us/files/GUID-424694BA-019A-4D05-86EF-F9CD0A69D92C.htm
[attributeeditor]: http://download.autodesk.com/global/docs/maya2014/en_us/files/GUID-67A58D31-4722-4769-B3E6-1A35B5B53BED.htm

And finally, File -> Publish.