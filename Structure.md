# ASE pipeline

ASE stands for Actions, Source, Effects. The program starts with a list of keyframes and a blank list which we will call our state. It iterates over all the keyframes, The state list gets set to the result of the keyframe.state() function with the state list itself as the parameter.

```py
state = []
for keyframe in keyframes:
    state = keyframe.state(state)
```

The state list is expected to be a list of Keyframe objects.

Next, we iterate over the state, calling the keyframe.composite() function with some parameters.

```py
for keyframe in state:
    keyframe.composite()
```