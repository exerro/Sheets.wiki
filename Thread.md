# Thread class

The thread class is a special kind of coroutine, designed for use with the multitasking aspect of [[Application]].

## Constructor

```lua
Thread( string f, ... )
Thread( function f, ... )
```

`...` are the arguments to initialise the thread with.

## Variables

#### running

`Thread.running` - `boolean`

Whether the thread has not finished and not been stopped.

## Methods

#### stop()

```lua
Thread:stop()
```

Stops the thread from running.

#### restart()

```lua
Thread:restart()
```

Starts the thread over.

#### resume()

```lua
Thread:resume( string event, ... )
```

Resumes the coroutine of the thread.