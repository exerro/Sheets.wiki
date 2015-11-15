# TextEvent Class

The TextEvent is used to pass text input events to [[Sheet]]s.

#### Extends [[Event]]

## Constructor

> Event creation is handled internally by [[Application]].

```lua
TextEvent( Event enum event, string text )
```

## Properties

#### text

`TextEvent.text` - `string`

The text of the event.