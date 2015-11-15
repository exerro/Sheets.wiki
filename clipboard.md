# The `clipboard` library

The `clipboard` library grants you access a global virtual container allowing you to copy and paste different types of data and share it across the whole of Sheets.

## Functions

#### get()

```Lua
data = clipboard.get( string mode )
```

Returns the value stored for the mode of clipboard given.

#### put()

```Lua
clipboard.put( table modes )
```

Puts a table of values into the clipboard. `modes` should be formatted as such:

```Lua
{
    modeOne = "valueOne";
    modeTwo = 2;
    -- ...
}
```

#### clear()

```Lua
clipboard.clear()
```

Empties the clipboard, setting all values to nil.