
***

1. When you need to access the Window object, add a parameter to the function that needs it with the name windowClass.

```py
def somefunction(windowClass):
    windowClass.timeline.scene.addItem(...)
```
And make sure to ALWAYS pass in the one and only Window object.

***

2. If a function takes a Param object instead of arguments, always put a comment what the function will expect in the Param object.

```py
"""
Expected params:
{
  "path":StringProperty(""),
  "speed":IntProperty(1)
}
"""
def source(params:Params):
    ...
```

***
