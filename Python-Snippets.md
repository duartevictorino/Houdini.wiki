##### Lock Transforms on Selected Nodes

```
for node in hou.selectedNodes():
    node.parm("tx").lock(True)
    node.parm("ty").lock(True)
    node.parm("tz").lock(True)
    node.parm("rx").lock(True)
    node.parm("ry").lock(True)
    node.parm("rz").lock(True)
    node.parm("sx").lock(True)
    node.parm("sy").lock(True)
    node.parm("sz").lock(True)

print node.name(), "Locked!"
```


##### Change Selected Nodes to a red colour

```
nodes = hou.selectedNodes()
color = hou.Color([1,0,0])

for node in nodes:
    node.setColor(color)
```


##### Check Environment Path

```
import os
for i in os.environ["PATH"].split(":"):
    print i
```