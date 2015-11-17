# Draggable Class

The Draggable is an object with word wrapped text (default centre aligned) which can be dragged by mouse.

#### Extends [[Sheet]]

#### Style options

- `colour` - The background colour.
- `colour.pressed` - The background colour when pressed.
- `textColour` - The text colour.
- `textColour.pressed` - The text colour when pressed.
- `horizontal-alignment` - The horizontal alignment.
- `horizontal-alignment.pressed` - The horizontal alignment when pressed.
- `vertical-alignment` - The vertical alignment.
- `vertical-alignment.pressed` - The vertical alignment when pressed.

## Constructor

```Lua
Draggable( number x, number y, number width, number height, string text )
```

## Implements
* [[IHasText]]

## Callbacks

> Note, this element uses the `onPreDraw()` and `onMouseEvent()` callbacks of [[Sheet]].

#### onDrag

```Lua
Draggable:onDrag()
```
Called when the draggable is moved.

#### onDrop

```Lua
Draggable:onDrop()
```
Called when the draggable is dropped.

#### onPickUp

```Lua
Draggable:onPickUp()
```
Called when the draggable is picked up.

#### onClick

```Lua
Draggable:onClick( number button, number x, number y )
```
Called when the draggable is clicked.

#### onHold

```Lua
Draggable:onHold( number button, number x, number y )
```
Called when the draggable is held.

## Properties

#### text

`Draggable.text` - `string`

The text shown by the draggable.

## Methods

#### setText
```Lua
Draggable:setText( string text )
```

Sets the text of the draggable.