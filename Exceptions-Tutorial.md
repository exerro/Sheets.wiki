# Exceptions tutorial

### Overview

For ease later on, Sheets works with a custom exception system. Rather than just throwing a plain-old-Lua error, it uses an OOP approach as well. This is where the [[Exception]] class comes in.

When an exception is thrown, it is done like either of these:

```lua
Exception.throw( XException( ... ) )
Exception.throw( XException, ... )
```

### Tracebacks

Exceptions contain what is called a 'stack traceback'. This is a list of all the bits of code where it was called from. An example stack traceback might look like this:

```lua
{
    "lib:27";
    "main:21";
    "Button:52";
    "Sheet:101";
}
```

This allows you to easily track down where the exception was thrown from, and exactly where in the program it was called from.

### Catching exceptions

You cannot catch an exception with a simple `pcall()`. You must use `Exception.try()`. Its syntax is as follows:

```lua
Exception.try (f) {
    Exception.catch (XException) (handler);
    Exception.catch "YException" (handler);
    Exception.default (handler);
}
```

That will try to execute the function `f`, and if it errors, will go through the list of catches/defaults until one matches, at which point the handler of that catch will be called with the exception.

A catch will match if the exception thrown is of the same type as the one the catch was called with. A default will match any exception.

### Custom exceptions

You can make custom exception types like this:

```lua
class "MyCustomException" extends "Exception"

function MyCustomException:MyCustomException( ... )
    return self:Exception( "MyCustomException", ... )
end
```

You would then be able to use `MyCustomException` as an exception type, and throw exceptions like:

```lua
Exception.throw( MyCustomException( ... ) )
```

and

```lua
Exception.throw( MyCustomException, ... )
```

### Catch handlers

Using the try-catch system, you can control what code is executed based on the exception. For example, you might want to catch a [[IncorrectConstructorException]] and write anything else to a file. To do this, you could use:

```lua
local function writelog( exception )
    local h = fs.open( "log", "a" )
    h.writeLine( tostring( exception ) )
    h.close()
end

local function err( exception )
    error( tostring( exception ), 0 )
end

Exception.try (f) {
    Exception.catch (IncorrectConstructorException) (err);
    Exception.default (writelog)
}
```