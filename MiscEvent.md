# MiscEvent Class

The MiscEvent is used to pass non interactive events to [[Sheet]]s, like `modem_message` events.

#### Extends [[Event]]

## Constructor

> Event creation is handled internally by [[Application]].

```lua
MiscEvent( Event enum event, string event, ... )
```

## Properties

#### event

`MiscEvent.event` - `string`

The name of the event.

#### parameters

`MiscEvent.parameters` - `table`

The parameters of the event.