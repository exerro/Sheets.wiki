### Extending and inheritance

If a class extends another class, it will not quote the inherited properties and methods of the super class. Instead, refer to the documentation of the super class, which will be linked near the top of the class documentation in question. The same goes for interfaces. Interface properties and methods will not be copied over, but will be linked to near the top of the class documentation in question.

### Parameter types

For types, a class name or Lua type will be given. Leave blank if any type is allowed.

### Optional parameters and defaults

Default values are indicated as follows:
```Lua
type name = default
```
Optional parameters simply contain the word `optional` before their type and name definition:
```Lua
optional type name
```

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

For classes, the documentation will be ordered as follows. Note that only relevant sections will be included, so some may be missing from some documentation files. Notice the use of syntax highlighting even for code that is invalid for Lua. The GitHub syntax highlighting engine does not throw errors or mess with the explicit type notations before arguments, so it is always nicer to enable the highlighter and profit from the colourful method names.
____
# Class Class

Class description.

#### Extends [Super Class](#extends)

[Misc information, things like [[Style]] options, etc]

## Constructor

```Lua
Class( typed parameters )
```

## Implements

* List of interfaces the class implements, with links to respective documentation.

## Callbacks

> Notes of used callbacks of super class, if any.

#### Callback name

```Lua
Class:callback( typed parameters )
```

Description of when the callback is called.

## Operator overloads

#### Overload metamethod

```Lua
Usage example
```

Description of overload

## Properties

#### Property name

`Class.variable` - `type` or [link to custom class type]

Description of variable.

## Methods

#### Method name

```Lua
typed return = Class:method( typed parameters )
```

Description of method.

## Static properties

#### Property name

`Class.variable` - `type` or [link to custom class type]

Description of static variable.

## Static functions

#### Function name

```Lua
typed return = Class.function( typed parameters )
```

Function description.

____
### Examples structure

All examples should be explained in text and more closely through comments in code. All examples must use syntax highlighting and must compile and run under the *current* Sheets version unless explicitly stated otherwise. The code should follow the indentation conventions of the Sheets source code, for example
```Lua
-- Use syntax highlighting for Lua

-- Comments start with a capital letter and have one space between the '--' and the text itself
-- Comments do not necessarily have to end with a full stop, but should follow correct grammar.

-- Global variables, classes, interfaces and global functions follow CamelCase and start with an upper case letter
class "CodeExample" extends "Example" {
    -- Indent with four spaces
    
    -- Leave a space before and after an assertion symbol and '='
    code = "";
}


-- Put a space after an opening and before an ending bracket
local instance = CodeExample( "local x = 9" )

-- But not if the function has no arguments
print()

-- Local variables follow camelCase and start with a lower case letter
local myTimer = os.startTimer( 10 / 2 )

if os.clock() > 3 then
    -- Explain conditions inside the do - end, then - end and repeat - until bodies, like this:
    -- If the computer is running for more than 3 seconds, exit the program
    error()
end
```

The examples are not a substitute for English-written documentation. They exist to help the reader understand the final concept, but all required knowledge should be previously explained by normal text. On the other hand, text documentation is *also not* a substitute for code examples. Without example code, the reader can get stuck or misunderstand the concept. When writing documentation, aim for a compromise which should be equal to about `7:3` ratio, 70% of written text backed by 30% of code examples. If you happen to add *more* examples than necessary, you can always create an examples page for the one you are working on and add a link to it in case the reader prefers to skip to real life usage.