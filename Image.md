# Image Class

> extends [[Sheet]]

The Image is a clickable object with bitmap image content.

> Note, this element uses the `onPreDraw()` callback.

## Constructor

```Lua
Image( number x, number y, string imagePath )
Image( number x, number y, string imageContent )
Image( number x, number y, table image )
```

> Note: `table image` should be formatted like 
```Lua
image[y][x] = { backgroundColour, textColour, character }
```

## Style options

- `shader` - The shader to apply.
- `shader.pressed` - The shader to apply when pressed.

## Callbacks

#### onClick
```Lua
Image:onClick( number button, number x, number y )
```

Called when the button is clicked.

#### onHold
```Lua
Image:onHold( number button, number x, number y )
```

Called when the button is held.

## Properties

#### text
`Image.text` - `string`

The text shown by the button.