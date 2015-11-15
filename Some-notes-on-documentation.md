### Extending and inheritance

If a class extends another class, it will not quote the inherited properties and methods of the super class. Instead, refer to the documentation of the super class, which will be linked near the top of the class documentation in question. The same goes for interfaces. Interface properties and methods will not be copied over, but will be linked to near the top of the class documentation in question.

### Parameter types

For types, a class name or Lua type will be given, or if left blank, suggests any type is allowed.

### Optional parameters and defaults

Default values and optional parameters are indicated like `type name = default` and `optional type name` respectively.

### Chainable methods

Some methods support [method chaining](https://en.wikipedia.org/wiki/Method_chaining). If a method is 'chainable', it will return `self`, meaning you can call another method directly after.
```Lua
-- This is really syntactic sugar but in fact helps to save space in source code files
myObject:methodA():methodB()

-- The following notation is equivalent
myObject:methodA()
myObject:methodB()

-- Method chaining is possible because methodA() is chainable, it return the self object
local obj = myObject:methodA()
print( obj == myObject )
--> true
```

### Class documentation structure

For classes, the documentation will be ordered as follows. Note that only relevant sections will be included, so some may be missing from some documentation files.

# Class Class

Class description.

> Extends [link to super]

## Constructor

```
Class( typed parameters )
```

## Implements

* List of interfaces the class implements, with links to respective documentation.

## Callbacks

### Callback name

```
Class:callback( typed parameters )
```

Description of when the callback is called.

## Operator overloads

### Overload metamethod

```
Usage example
```

Description of overload

## Variables

### Variable name

`Class.variable` - `type` or [link to custom class type]

Description of variable.

## Methods

### Method name

```
typed return = Class:method( typed parameters )
```

Description of method.

## Static variables

### Variable name

`Class.variable` - `type` or [link to custom class type]

Description of static variable.

## Static functions

### Function name

```
typed return = Class.function( typed parameters )
```

Function description.