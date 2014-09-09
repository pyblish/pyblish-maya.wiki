[](http://assets.diylol.com/hfs/e87/99f/396/resized/success-baby-meme-meme-generator-aww-yeah-eaaa90.jpg)

# Creating your first plugin

You're probably burning with the desire to re-define selection, validation, extraction and conform all in one go, but let's stick with those baby steps and implement just one plugin!

### Our plugin, the historian

We'll be continuing our journey from where the previous tutorial left off and validate our cube just a little bit more. This time, we'll make sure that it lives up to those quality standards and that it doesn't have any history left behind from modeling.

### A little strategy

Let's take a moment to think about how we want this to go down.

In a nutshell, we want a plugin to look at our cube and determine whether or not it has history attached. We can probably utilise the `maya.cmds` module, but which command specifically?

[`maya.cmds.listHistory()`][listhistory] looks good, let's try that.

```python
>>> history = cmds.listHistory('myCube_GEO')
>>> print history
[u'myCube_GEOShape', u'polyCube1']
```

Hmm, the command does indeed give us the history of our node, but it also returns a shape node. Looks like we'll also need to check for those before making our evaluation.

```python
>>> for node in history:
...    if cmds.nodeType(node) is not "mesh":
...        print "This node has history!"
...        break
```

That should do it. Now we have a way of looking at `myCube_GEO` and determine whether or not it has any history attached. We want our validator to catch this and prevent the user from publishing until this has been remedied.

[listhistory]: http://help.autodesk.com/cloudhelp/2015/ENU/Maya-Tech-Docs/CommandsPython/listHistory.html