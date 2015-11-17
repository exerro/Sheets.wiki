# Text Class

The Text is an object with word wrapped text.

#### Extends [[Sheet]]

#### Style options

- `colour` - The background colour.
- `textColour` - The text colour.
- `horizontal-alignment` - The horizontal alignment.
- `vertical-alignment` - The vertical alignment.

## Constructor

```Lua
Text( number x, number y, number width, number height, string text )
```

## Implements
* [[IHasText]]

## Callbacks

> Note, this element uses the `onPreDraw()` callback of [[Sheet]].

## Properties

#### text
`Text.text` - `string`

The text shown by the object.

## Methods

#### setText
```Lua
Text:setText( string text )
```

Sets the text of the object.