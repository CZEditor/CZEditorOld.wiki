# Source object

Has a human readable name variable, and a Params object that holds the defaults for the expected params.

It has a .source() function that takes a Params object and the parentclass (the parentclass is expected to be the Window object)

# Action object

Has a human readable name variable, and a Params object that holds the defaults for the expected params.

It has a .action() function that takes a Params object, a list of Keyframes named "state" and a Keyframe.

The action function is expected to return a new list of Keyframes.

The object also has a .handle() function that is expected to return a list of QGraphicsItem's.

# Effect object

Is similar to the action object, the differences are:

Instead of a .action() function, it has a .effect() function, which takes a Source object and the parentclass which is expected to be the Window object.

It is called during the creation of a OpenGL list.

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

The Keyframe object also has three functions
```py
def source(self,parentclass):
    return self.params.source.function(self.params.source.params,parentclass)
def action(self,state):
    for action in self.params.actions:
        state = action.function(action.params,state,self)
    return state
def effect(self,source,parentclass):
    for effect in self.params.effects:
        effect.function(effect.params,source,parentclass)
```

# ASE pipeline

ASE stands for Actions, Source, Effects. The program starts with a list of keyframes and a blank list which we will call our state. It iterates over all the keyframes, The state list gets set to the result of the keyframe.state() function with the state list itself as the parameter.

```py
state = []
for keyframe in keyframes:
    state = keyframe.action(state)
```

The state list is expected to be a list of Keyframe objects.

Next, we iterate over the state, calling the keyframe.composite() function with the parentclass and the keyframe source. In this context, parentclass is the Window object.

```py
for keyframe in state:
    keyframe.effect(keyframe.source(),parentclass)
```