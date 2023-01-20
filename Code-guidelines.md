# Variable names

- `windowObject` : **Variable, Argument** : Always the one and only Window object.
- `frame` : **Argument** : The time expressed in project frames since the keyframe start.
- `params` : **Argument** : Expected Params object.



***

1. If a function needs to access the Window object, pass in the windowObject parameter

```py
def somefunction(windowObject):
    windowObject.timeline.scene.addItem(...)
```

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

3. Conform to a standard. The program expects a function to behave a certain way and that expectation should not be disregarded.

All ASE objects must have:
- A name variable.
- A default params object which the functions inside the object will expect.

```py
class SomeSource:
    name = "Some Source"
    params = Params({
        "path":StringProperty(""),
        "speed":IntProperty(1)
    })
```

Functions for each type of object, note that each one is optional and doesn't need to exist

## Source

- `image(params:Params,keyframe:Keyframe,frame:int)` Takes the expected params, the keyframe which contains the object, and frame. 
Returns a numpy array with shape (image_height,image_width,4)

- `sound(params:Params,keyframe:Keyframe,sample:int)` Two first arguments are the same, and sample is the start sound sample. Returns a numpy array with shape (1024,2) and samples are in project sample rate.

- `timelineItem(params:Params,keyframe:Keyframe,windowObject)` Returns a list of timeline gizmos, initalized with the same arguments.

- `seek(params:Params,frame:int)` Returns nothing, called in a thread. Intended for pre-seeking streams and other slow-to-seek objects.

- `viewportItem(params:Params)` Returns a list of viewport gizmos, initialized with the params.
