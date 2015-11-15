# Parameters library

The parameters library is a small utility to help with type checking function parameters.

## Functions

### check()

```lua
parameters.check( number argc, ... )
```

> Explanation below.

### checkConstructor()

```lua
parameters.checkConstructor( Class class, number argc, ... )
```

> Explanation below.

---

Both these functions are used to check arguments that are passed to a function. If the argument types are incorrect, they throw an exception. They take `argc`, which is the number of arguments the function being checked expects. `checkConstructor()` also takes the Class of the instance which is being constructed.

The `...` are the arguments passed to the function being checked, and should be in triplets like this: `string name, string/Class type, value`. For example, if a function takes a number `x`, you could use:

```lua
parameters.check( 1, "x", "number", x )
```

or if it takes a Sheet `child` in a constructor:

```lua
parameters.checkConstructor( self.class, 1, "child", Sheet, child )
```