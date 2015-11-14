# Classes Tutorial

### Overview

A class is a table that contains a bunch of variables and functions. Using Lua's metatable functionality, classes behave in special ways, for example, you can call them to create an instance.

In Sheets, you define a class like this:

```lua
class "ClassName" [modifiers] {
    -- variables
}
```

For now, you can ignore the `[modifiers]` part. Once you've made a class, it will be in the global environment with the name you gave it. The name you give the class should be descriptive, for example `Button` or `KeyboardEvent`, and should be camel case starting with an upper case letter. This helps you to differentiate between libraries and classes.

OOP is a major part of Sheets, and classes are the core aspect of it.

> OOP is a programming concept organized around objects rather than "actions" and data rather than logic.

### Instances

When a class is defined, it is possible to make instances of that class. Each instance will have the same properties as its parent class, but is unique to all other instances of that same class. It could be said that the class simply describes what the instance should look like.

You create an instance by calling the class, as if it were a function:

```lua
local instance = SomeClass()
```

Some classes require or allow you to pass in values when you create an instance, for example a `Button`:

```lua
local button = Button( x, y, width, height, text )
```

### Terminology

There are some terms that will be used extensively throughout this and other tutorials.

##### instance

An instance is an object of a class.

##### property, variable, attribute

All refer to non-function variables of the class or instance.

##### method

A method is a function that is used with instances and uses colon notation. An example method might be this:

```lua
Instance:setX( 5 )
```

##### constructor

A constructor is a method that is called when an instance is created. If you have a class called `Class`, and a method called `Class`, that method will be called when an instance is created. More on this later.

##### static

A static variable or function is one that should be used with the class itself, rather than an instance. An example static function might be this:

```lua
Class.setCustomConstructor( constructor )
```

### Syntax

Having a common syntax/coding style across files is useful for finding information and making changes later on. With Sheets, the following style is recommended for classes:

```lua
[local variables]

[local functions]

class "ClassName" [modifiers] {
    [variables]

    [static variables]
}

[static functions]

[constructor]

[methods]
```

Methods and variables should be lower camel case. Methods should be defined with colon notation as follows:

```lua
function ClassName:methodName( arguments, ... )

end
```

Local functions should be defined similarly:

```lua
local function f( arguments, ... )

end
```

### Constructors

Constructors, as mentioned above, are functions called when an instance is created. Take this as an example:

```lua
class "Something" {}

function Something:Something( ... )

end
```

When creating an instance of `Something`, the constructor method is called (once the instance has been fully created, i.e. metatables set up). It is also given the arguments the class was called with, so calling `Something( 1, 2 )` would pass `1` and `2` to the constructor.

### Using `self`

Lua has a keyword, `self`, which is great for OOP. When used with colon notation, the variable `self` is a reference to the instance the method is being called on. Take this as an example:

```lua
class "Person" {
    name = ""; -- even if the variable will be defined in the constructor, list it here, with some value that shows it is not final or a default, such as 0 or ""
}

function Person:Person( name )
    self.name = name -- self is the newly created instance
end

function Person:printName()
    print( self.name ) -- self is some instance
end

local a = Person "Benedict"
local b = Person "Allen"

a:printName() --> Benedict
b:printName() --> Allen

print( a.name ) --> Benedict
print( b.name ) --> Allen
```