# Params

The Params object is a container holding keyed variables. It can be accessed like a class or a dictionary. Each dictionary inside the Params object gets turned into a Params object.

#

Examples:
```py
param = Params({"Key1":Thing,"Key2":Abc})
param.Key1 => Thing
param.Key2 => Abc
param["Key1"] => Thing
param["Key2"] => Abc
param.Key1 = SomethingElse
param.Key1 => SomethingElse

gate = Params(
  {
    "inverted":
    [
      {"one":"one","zero":"zero"},
      {"one":"zero","zero":"one"}
    ]
  }
)
gate.inverted[0] => Params(...)
gate.inverted[0].one => "one"
gate.inverted[1].one => "zero"
gate.inverted[1]["zero"] => "one"
```

# ParamLink

A ParamLink object lets you pass a Params key as a reference. It will directly influence a single Params object key without having to worry what the key name actually is.

* To read from the ParamLink, simply call it as a function.
* To set the value of the ParamLink, call the .set(value) function.

#

Examples:
```py
param = Param({"name":"Jim"})
name = ParamLink(param,"name")

name() => "Jim"
name.set("Bob")
name() => "Bob"
param.name => "Bob"

```

# Selectable

A Selectable object is a named tuple with a built-in accessor which stores an index called the "selector". To create a Selectable object, create it with the initial selected index and a list/tuple structured like this: `(("Name",object),("Name",object)...)`

* To get the selected value, call the object like a function.
* To change the selector index, set the .index property to the value you want. 
* To get the name of the selected value, call .name()
* To get all the names, get the .names variable

Examples:
```py
dropdown = Selectable(0,(("Alpha",AlphaComposite),("Add",AddComposite),("XOR",XorComposite)))
dropdown() => AlphaComposite
dropdown.name() => "Alpha"
dropdown.names => ("Alpha","Add","XOR")
dropdown.index = 1
dropdown() => AddComposite
dropdown.index = 2
dropdown() => XorComposite
dropdown()(SomeImage1,SomeImage2) => Image
```