# Inheritance Tutorial

### Overview

Sometimes, multiple classes share a common 'base'. For example, all GUI components have a position which can be animated, an ID, a width and height, and potentially a parent. It would be ridiculous to implement this code over and over in each element, so we use something called 'inheritance'.

Simply put, there is one class (a 'super' class), which contains the generic, shared, properties and methods, and then other classes ('child' or 'sub' classes) which 'extend' the super class.

Syntactically, you define a sub/child class like so:

```lua
class "Sub" extends "Super" {

}
```

All the properties and methods of the super class will be present in the child unless overridden. You could say that the sub-classes inherit the values from the super class.

Any class can extend any other class. However, a class can only extend **one** other class. Multiple inheritance is not supported. See [[Interfaces Tutorial]] if multiple inheritance is required.

### Accessing super values.

A child class is perfectly capable of overriding a method. Sometimes, it is necessary to do this, but still use the original. For cases like this, instances have access to `self.super`. `self.super` is, in ways, the instance created as if it were a member of its super class. By using `self.super:method()`, you can call the method of the super class, rather than the overridden method of the instance itself. If the member class extends a class which extends another class, you can use `self.super.super`, and so on.

```lua
class "Base" {}

function Base:print()
    print "I was printed"
end

class "Child" extends "Base" {}

function Child:print()
    print "I was overridden, but..."
    self.super:print()
end

local a = Child()
a:print()
--> I was overridden, but...
--> I was printed

local b = Base()
b:print()
--> I was printed
```

### When and when not to use inheritance.

- [x] Child classes use 90%+ of the super class.
- [x] More than one child class.
- [x] Children have a lot in common.
- [ ] Many of the child classes don't use things from the super class.
- [ ] Just one child class.
- [ ] Children have very little in common.