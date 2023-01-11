# Source object

Has a human readable name variable, and a default params object.

# Keyframe object

A keyframe object stores an integer which is named "frame", and a Params object which are the params of the keyframe.
The params are expected to be structured in this way:

```
source:
| function: ... # SomeValue
| params:
| | ...: ... # SomeKey: SomeValue
actions:
[ #List
--------------- #Element
| function: ...
| params:
| | ...: ...
---------------
| function: ...
| params:
| | ...: ...
---------------
...
]
effects:
Same as actions
```


# ASE pipeline

ASE stands for Actions, Source, Effects. The program starts with a list of keyframes and a blank list which we will call our state. It iterates over all the keyframes, The state list gets set to the result of the keyframe.state() function with the state list itself as the parameter.

```py
state = []
for keyframe in keyframes:
    state = keyframe.state(state)
```

The state list is expected to be a list of Keyframe objects.

Next, we iterate over the state, calling the keyframe.composite() function with the parentclass. In this context, parentclass is the Window object.

```py
for keyframe in state:
    keyframe.composite(parentclass)
```