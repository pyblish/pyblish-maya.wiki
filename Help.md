#### `# ImportError: No module named pyblish_maya #`

This can happen when Pyblish hasn't been set-up correctly to your `PYTHONPATH`, or not added to your `sys.path`. Here are a few debugging tips.

```python
import sys

pyblish_path = r"/path/to/pyblish-maya/pyblish_maya/pythonpath"
sys.path.insert(0, pyblish_path)

import pyblish_maya
```

> If you installed a distribution, replace `x` with the name of your distribution. For example, `win` or `osx`.