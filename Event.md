# Event Class

The Event class is used to pass events to components in a [[Screen]]. It is an abstract class, meaning it is not used directly, but rather through subclasses.

## Methods

#### is()

```lua
bool is = Event:is( Event enum event )
```

Returns whether the event is of the type given. `event` should be a member of the [[Event Enum]].

#### handle()

```lua
Event:handle( Sheet handler )
```

Used by a [[Sheet]] when it handles the event, so that other Sheets can tell the event has been handled and by what.