# Timer library.

The timer library adds in methods for queuing timers and getting the time between frames.

## Functions

#### new()

```
number CCID = timer.new( number time )
```

Returns the ComputerCraft timer ID of a timer that will fire in `time` seconds, while avoiding the duplication of timers (so preferred to `os.startTimer()`).

#### queue()

```
number ID = timer.queue( number time, function response )
```

Queues a function `response` to be called in `time` seconds, returning the ID of the timer so it can be cancelled.

#### cancel()

```
timer.cancel( number ID )
```

Cancels a timer started with `queue()`.

#### update()

```
timer.update( number CCID )
```

Updates all running timers, triggering callbacks if necessary. Takes a ComputerCraft timer ID.

> Note, this is done internally by the `Application` class.