![](http://4.bp.blogspot.com/-jvo-FDJ4CKc/TZ4IrOxhHeI/AAAAAAAAAO4/OBxr6A3BJYg/s1600/fight+the+power.jpg)

> This guide assumes you've got a freshly installed version of Maya and that you haven't changed it's project directory.

By the end of this page, sir, *you* will have made your first publish. Just follow these steps one by one and we'll take you through how to make it happen.

- [Create something](#create-something)
- [Select it](#select-it)
- [Make it publishable](#make-it-publishable)
- [Publish](#publish)
 - [Error!](#error!)
- [Dissection](#dissection)
 - [The Power of Plugins](#the-power-of-plugins)
 - [5 minutes later](#5-minutes-later)

# Create something

How about a cube.

1. In your `Create` menu
2. Click `Polygon Primitives`
3. Followed by `Cube`

Or type the following in your script editor.

```python
from maya import cmds
cmds.polyCube(name='myCube')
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

If you didn't have `myCube` selected when you created the set, make sure to add it to the set, either by dragging-and-dropping or by typing:

```python
cmds.sets('myCube', addElement='MyCube')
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

**Error!**

```python
# Error:
# ValueError: The following nodes were misnamed
# 	myCube
```

Uh-oh. It looks like our Cube wasn't named according to the naming conventions. Let's try and remedy this. Currently, the naming convention is for everything you publish to always have a three-letter extension.

1. Rename `myCube` to `myCube_GEO`
2. Re-run the publish

If everything went as it should, you should see a message in your script editor.

```bash
pyblish.main: Finished successfully
```

[chan]: http://download.autodesk.com/global/docs/maya2014/en_us/files/GUID-424694BA-019A-4D05-86EF-F9CD0A69D92C.htm
[attributeeditor]: http://download.autodesk.com/global/docs/maya2014/en_us/files/GUID-67A58D31-4722-4769-B3E6-1A35B5B53BED.htm

# Dissection

Ok, let's back up a second and reflect on what happened. There are a couple of questions left unanswered from running your first publish above.

1. Where did the publish go?
1. Why did it go there?
1. Where did the naming convention come from?
1. Why did we have to add the two attributes, `publishable` and `family`?
1. Why did we have to put `myCube` into a selection set?

Let's start from the top. 

1. To your workspace.
1. Because the plugin `extract_as_ma` put it there.
1. From the plugin `validate_naming_convention`.
1. Because the plugin `select_object_set` was looking for it.
1. Because the plugin `select_object_set` was looking for this too.

Too direct? Let's have a closer look.

### Where did the publish go?

If you look within your project directory, you'll notice that you've now got a new folder called `published`.

```
C:\Users\marcus\Documents\maya\projects\default\published
```

This is where Pyblish chose to store `MyCube` when you hit the Publish button. But how did it know to do that? And why did it put it in a subdirectory that looks like the current date and time, followed by a few other directories?

- [ ] [[/images/octicon-file-directory.png]] published
 - [ ] [[/images/octicon-file-directory.png]] 20140907-174550
   - [ ] [[/images/octicon-file-directory.png]] demo.model
     - [ ] [[/images/octicon-file-directory.png]] MyCube

And how did it know to produce 4 files?

- [ ] [[/images/octicon-file-directory.png]] MyCube
 - [ ] [[/images/octicon-file.png]] MyCube.ma
 - [ ] [[/images/octicon-file.png]] MyCube.mb
 - [ ] [[/images/octicon-file.png]] MyCube.obj
 - [ ] [[/images/octicon-file.png]] MyCube.mtl

Well, the answer lies in the plugins.

#### The Power of Plugins

As mentioned earlier, Pyblish is a Framework. This means that very little is supplied to you by default and that most of it is expected to be provided by you. The reason it is a framework is because it can be very difficult to predict how you would like your content validated and exported from any application. In fact, it's quite impossible.

> If there are no defaults, then how did it know to do all of the above?

In a nutshell, because we've included a few plugins to do basic things, like getting you though this tutorial. 

> Aren't those defaults?

Not quite. To better understand why this is, let's have a look at how Pyblish works.

- [The Pyblish Process][process]

### 5 minutes later

> Ok, so by putting `myCube_OBJ` in the `MyCube` selection set, we expose it to the Selection step of the process?

Exactly!

```yaml
publishable (bool): True
family (string): "demo.model"
```

It then collects all of the content of this selection set and passed it on to the next process, validation.

[process]: https://github.com/abstractfactory/pyblish/wiki/End-User-Pyblish-Process
