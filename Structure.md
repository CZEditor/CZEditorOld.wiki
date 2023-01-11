# ASE pipeline

ASE stands for Actions, Source, Effects. The program starts with a list of keyframes and a blank list which we will call our state. It iterates over all the keyframes, The state list gets set to the result of the keyframe.action() function with the state list itself as the parameter.