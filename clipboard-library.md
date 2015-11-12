# Clipboard library.

The clipboard allows you to copy and paste different types of data and share it across the whole of Sheets.

### Functions

##### get

```
data = clipboard.get( string mode )
```

Returns the value stored for the mode of clipboard given.

##### put

```
clipboard.put( table modes )
```

Puts a table of values into the clipboard. `modes` should be formatted as such:

```lua
{
    modeOne = "valueOne";
    modeTwo = 2;
    -- ...
}
```

##### clear

```
clipboard.clear()
```

Empties the clipboard, setting all values to nil.